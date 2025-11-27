# InventoryItem
ScriptableObject (classe usada para armazenar dados que pode ser instanciada como um asset)
Cada instância da classe representa um item que é adicionado ao inventário do jogador

```csharp
[CreateAssetMenu(fileName = "InventoryItem", menuName = "Scriptable Objects/InventoryItem")]
public class InventoryItem : ScriptableObject
{
    public string itemName;
    public int itemAmount;
    public bool canStack;
    public Sprite itemIcon; //ícone da interface
    public int id; //usado para identificar no item na lista 
}
```

- itemName: nome do item para identificação no jogo.
- itemAmount: quantidade do item que o jogador tem.
- canStack: define se o jogador pode ter mais de um item no mesmo espaço do inventário.
- itemIcon: ícone do item na interface do inventário.
- id: identificador do item na lista no objeto [DefaultData](https://github.com/CogitarePath/CogitarePathJogo/wiki/Sistema-de-salvamento#defaultdata), para carregamento do inventário.



# IPlayerInteraction
É uma interface, não sendo instanciada. Uma classe pode herdar de várias interfaces e apenas uma outra classe, assim, as classes podem usar esse métodos e ainda herdar de qualquer outra classe

```csharp
public interface IPlayerInteraction
{
    bool Interaction(); // método genérico para todas as interações

    string InteractionMessage(bool completedInteraction); // mensagem quando o jogador aperta E

    public string LookMessage(); //mensagem na tela quando o jogador olha
}
```
Todos os objeto de cena que realizam uma ação com interação do jogador herdam dessa classe. O método LookMessage é chamado quando o jogador se aproxima do objeto, retornando uma mensagem que indica como o jogador pode interagir com o objeto. O método Interaction contém código executando essa interação e seu retorno (true/false) indica se o jogador possui o que é necessário para realizá-la. Então, InteractionMessage recebe esse retorno, mostrando uma mensagem relacionada ao resultado da tentativa de interação.


# InventoryControl
Contém a lista de itens que compõem o inventário e os objetos na interface que mostram ele. Deve ser instanciado no objeto vazio “Controller”

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class InventoryControl : MonoBehaviour
{
    public static InventoryItem[] items = new InventoryItem[5]; //array do inventário

    public static InventoryItem emptyItem; //item de espaço vazio

    [SerializeField] private DefaultData itemsLookup; //scriptableObject com os dados padrão p/ pegar os itens

    [SerializeField] private GameObject[] itemAmounts;
    [SerializeField] private GameObject[] itemImages;

    [SerializeField] private Sprite[] amountSprites;

```

- itemsLookUp: O objeto DefaultData para obter o item vazio.
- itemAmounts: textos na interface que ficam nos espaços de cada item. 
- itemImages: imagens de cada item do inventário nos espaços.
- amountSprites: os sprites 2D dos números desenhados para as quantidades no inventário. Cada índice da lista deve contar a imagem com o número correspondente ao valor do índice mais 1 (já que os índices iniciam no 0, mas quando se tem 0 de um item, a quantidade não é mostrada).

## Start

```csharp
    void Start()
    {
        emptyItem = itemsLookup.defaultItems[0];
        UpdateInventoryUI();
    }
```
Pega o objeto correspondente ao item nulo no objeto 'DefaultData'.
Assim que o jogador entra na cena, atualiza a interface.

## GetItem
Chamado por todos os objetos que entregam um item ao jogador. Recebe este item

```csharp
    public bool GetItem(InventoryItem givenItem)
    {
        Debug.Log(items[0].itemName);
        for (int i = 0; i < Inventory.items.Length; i++)
        {
            //procura por um item com o mesmo nome do item recebido
            if (Inventory.items[i].itemName == givenItem.itemName && givenItem.canStack)
            {
                //se esse item puder ser juntado, apenas aumenta a quantidade possuída
                Inventory.items[i].itemAmount += givenItem.itemAmount;
                UpdateInventoryUI();
                return true;
            }
        }

        // se o jogador não possuir o item ou ele não puder ser juntado
        // procura por um espaço vazio
        for (int i = 0; i < Inventory.items.Length; i++)
        {
            // pega o espaço vazio pelo nome
            if (Inventory.items[i].itemName == emptyItem.itemName)
            {
                Inventory.items[i] = givenItem;
                UpdateInventoryUI();
                return true;
            }
        }

        // se ambas operações acima falharem, não adiciona o item
        return false;
    }
```
Primeiro, busca cada item do inventário para verificar se o jogador já tem ele, se sim, apenas aumenta sua quantidade, senão faz o mesmo procurando um espaço vazio, colocando o item novo nele. Em ambos, atualiza a interface para mostrar a mudança e retorna ‘true’, confirmando que o item foi adicionado.
Se não houver nenhum espaço pro item novo, retorna que a adição dele falhou.

## UseItem
Chamado por todos os objetos que precisam de um item do jogador para realizar uma função. Recebe esse item e a quantidade necessária para a ação

```csharp
    public bool UseItem(InventoryItem item, int amountUse)
    {
        for (int i = 0; i < items.Length; i++)
        {
            // procura pelo item da interação no inventário pelo nome
            if (items[i].itemName == item.itemName)
            {
                items[i].itemAmount -= amountUse;
                if (items[i].itemAmount < 1)
                {
                    items[i] = emptyItem;
                }
                UpdateInventoryUI();
                return true;
            }
        }
        // se o jogador não possui o item:
        return false;
    }
```
Procura se um dos itens no inventário é o item necessário pelo nome e, ao achar, tira a quantidade utilizada na ação e, se usar toda a quantidade do item, remove ele do inventário.


## UpdateInventoryUI
Chamado sempre que há alguma alteração no inventário, para que ela apareça na interface

```csharp
    private void UpdateInventoryUI()
    {
        for (int i = 0; i < items.Length; i++) {
            Debug.Log(items[i].itemAmount);
            if (items[i].itemAmount != 0)
            {
                itemAmounts[i].GetComponent<Image>().sprite = amountSprites[items[i].itemAmount -1];
            }
            else
            {
                // se a quantidade for 0 (item vazio), remove o número
                itemAmounts[i].GetComponent<Image>().sprite = emptyItem.itemIcon;
            }
                itemImages[i].GetComponent<Image>().sprite = items[i].itemIcon;
        }
    }
```
Passa por cada item, atualizando sua quantidade e imagem. O item vazio possui uma imagem completamente transparente, que não mostra nada.


# Inventory
Controla as interações do jogador com os objetos do mundo. Deve ficar no objeto do jogador para detectar colisões com ele. Herda do InventoryControl para acessar seus métodos.

``csharp
public class Inventory : InventoryControl
{
    public TextMeshProUGUI interactionMessage; //mensagem que aparece quando o jogador olha/interage

    private bool hasInteractionMessage = false; 

```

- interactionMessage: texto na interface que aparece quando o jogador olha para ou interage com um objeto.
- hasInteractionMessage: verifica se há alguma mensagem de interação especial na tela.

## Métodos de colisão para interagir

```csharp
 void OnTriggerStay(Collider other)
    {
        // verifica se o objeto tem o script de interação
        if (other.gameObject.TryGetComponent<IPlayerInteraction>(out IPlayerInteraction itemScript))
        {
            Interact(itemScript);
        }
    }

    void OnTriggerExit(Collider other)
    {
        if (!hasInteractionMessage)
        {
            interactionMessage.text = "";
        }
    }
```
Enquanto o jogador estiver em um colisor 'Trigger', busca se ele possui o script para interações.
Quando o jogador sair da área do 'Trigger', remove a mensagem de interação, caso não haja mensagem especial sendo mostrada. Isso permite com que a mensagem padrão aparece apenas quando o jogador está na área do objeto e mantém a mensagem especial na tela mesmo quando ele sair.

## Interact

```csharp
private void Interact(IPlayerInteraction itemScript)
    {      
            if (Input.GetKeyDown(KeyCode.E))
            {
                StartCoroutine(DisplayMessage(itemScript, itemScript.Interaction()));
            Debug.Log(itemScript);
                return;
            }
            if (!hasInteractionMessage)
            {
                interactionMessage.text = itemScript.LookMessage();
            }
      
        }
```
Se o jogador apertar E, chama o método de interação do objeto e uma Coroutine para mostrar a mensagem resultante da interação. Se não houver nenhuma mensagem especial aparecendo, mostra a mensagem


```csharp
    IEnumerator DisplayMessage(IPlayerInteraction itemScript, bool interactionCompleted)
    {
        Debug.Log("Message");
        //mostra a mensagem por 4 segundos e depois apaga ela
        hasInteractionMessage = true;
        interactionMessage.text = itemScript.InteractionMessage(interactionCompleted);
        yield return new WaitForSeconds(4f);
        interactionMessage.text = "";
        hasInteractionMessage = false;
    }
```
Quando o jogador pressionar E, realiza a ação do objeto e chama o método 'InteractionMessage' do objeto, usando o valor retornado pelo método de interação para mostrar a mensagem correspondente. Enquanto mostra a mensagem, ‘hasInteractionMessage’ é verdadeiro. Isso mantém a mensagem especial na tela por mais tempo.


# Interactable
Classe abstrata (não é instanciada) com atributos e métodos para todos os objetos com interação

```csharp
public abstract class Interactable : MonoBehaviour
{
    [SerializeField] protected string actionMessage;
    [SerializeField] protected string lookMessage;
    [SerializeField] protected string failMessage;

}
```
actionMessage: mensagem que aparece quando o jogador aperta ‘E’ e o objeto realiza sua ação
lookMessage: mensagem que aparece enquanto o jogador olha para o objeto sem interagir, indicando como ele deve usar o objeto
failMessage: aparece caso a interação falhe (o jogador não possui o item necessário, por exemplo)

# InteractableSave
Classe que herda os atributos de Interactable e possui atributos e método para os objeto que precisam ter seu estado salvo.

```csharp
public abstract class InteractableSave : Interactable
{
    [SerializeField] protected bool destroyObj;

    // guarda se o objeto já realizou sua ação
    public bool WasUsed;

    //identificador para salvar o estado do objeto
    public string InteractableId;

    public abstract void LoadUsed();
}
```

destroyObj: se verdadeira, o objeto é destruído quando o jogador interage
wasUsed: usada para salvar se o objeto já realizou sua função
InteractableId: id do objeto no arquivo de salvamento, correspondente aos dados salvo dele.
LoadUsed(): método abstrato (pode ser sobrescrito e reutilizado por outras classes) que carrega o objeto como se já tivesse sido interagido após a troca de cena. É diferente para cada objeto.


InterfaceInteraction
Classe que herda de ‘Interactable’ e serve a mesma função, com método e atributos para serem utilizados em todos as interações que involvem um elemento visual na interface

```csharp
    [SerializeField] protected GameObject objectInstance;
    [SerializeField] protected GameObject UIElementPrefab;
    [SerializeField] protected GameObject MainCanvas;
    [SerializeField] protected GameObject InteractionCanvas;

```
UIElementPrefab: um prefab do objeto que aparecerá na interface do jogador após a interação
objectInstace: a instância do prefab que está na tela
MainCanvas e InteractionCanvas: cada cena possui dois canvas, um com elemento permanentes, como a interface do inventário e as barras de vida e sanidade, enquanto o outro fica normalmente desabilitado e conterá os prefabs instanciados nessas interações.

```csharp
    static protected bool canvasSwitched;
    public bool CanClose = false;
```  

cavasSwitched controla se o canvas ativo é o principal (valor falso) ou o de interação (valor verdadeiro
canClose verifica se o objeto na interface pode ser “fechado” (ou removido da tela)

```csharp
    public void SwitchCanvas()
    {
        canvasSwitched = !canvasSwitched;
        if (canvasSwitched)
        {
            MainCanvas.SetActive(false);
            InteractionCanvas.SetActive(true);
        }
        else
        {
            MainCanvas.SetActive(true);
            InteractionCanvas.SetActive(false);
        }
    }


    public IEnumerator Delay(float delayTime)
    {
        CanClose = false;
        yield return new WaitForSeconds(delayTime);
        CanClose = true;
    }

```

Ambos são chamados pelos objetos quando o jogador interage com eles. SwitchCanvas desativa o canvas que estava ativo, trocando entre o principal e o das interações.
Delay impede que o jogador feche o elemento da interface antes de certo tempo, antes de ver o objeto.
