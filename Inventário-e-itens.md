InventoryItem
ScriptableObject (classe usada para armazenar dados que pode ser instanciada como um asset)
Cada instância da classe representa um item que é adicionado ao inventário do jogador

```csharp
public class InventoryItem : ScriptableObject
{
    public string itemName;
    public int itemAmount;
    public bool canStack;
    public Sprite itemIcon;
    public int id;
}
```
itemName: nome do item para identificação no jogo
itemAmount: quantidade do item que o jogador tem
canStack: define se o jogador pode ter mais de um item no mesmo espaço do inventário
itemIcon: ícone do item na interface do inventário
id: identificador do item


IPlayerInteraction
Interface (não é instanciada) com um método que retorna uma mensagem para quando o jogador olha para um objeto com interação, quando ele tenta interagir e, caso a interação tenha sucesso (determinado no parâmetro ‘completedInteraction’), retorna uma mensagem confirmando a interação.


```csharp
    bool Interaction(); // método genérico para todas as interações

     // mensagem quando o jogador aperta R
    string InteractionMessage(bool completedInteraction); 

    public string LookMessage(); //mensagem na tela quando o jogador olha
```
Uma classe pode herdar de várias interfaces e uma outra classe, assim, as classes podem usar esse métodos e ainda herdar de qualquer outra classe.



InventoryControl
Contém a lista de itens que compõem o inventário e os objetos na interface que mostram ele. Deve ser instanciado no objeto vazio “GameManger”

```csharp
    public static InventoryItem[] items = new InventoryItem[5]; //array do inventário

    public static InventoryItem emptyItem; //item de espaço vazio

    [SerializeField] private DefaultData itemsLookup; //scriptableObject com os dados padrão 

    [SerializeField] private TextMeshProUGUI[] itemAmounts;
    [SerializeField] private GameObject[] itemImages;
```

itemsLookUp: colocar no inspector
itemAmounts: textos na interface que ficam nos espaços de cada item. Colocar no inspector
itemImages: imagens de cada item do inventário nos espaços. Colocar no inspector


GetItem
Chamado por todos os objetos que entregam um item ao jogador. Recebe esse item e seu retorno 

```csharp
    public bool GetItem(InventoryItem givenItem)
    {
        for (int i = 0; i < Inventory.items.Length; i++)
        {

            if (Inventory.items[i].itemName == givenItem.itemName && givenItem.canStack)
            {
                Inventory.items[i].itemAmount += givenItem.itemAmount;
                UpdateInventoryUI();
                return true;
            }
        }
        for (int i = 0; i < Inventory.items.Length; i++)
        {
            if (Inventory.items[i].itemName == emptyItem.itemName)
            {
                Inventory.items[i] = givenItem;
                UpdateInventoryUI();
                return true;
            }
        }
        return false;
    }
```
Primeiro, busca cada item do inventário para verificar se o jogador já tem ele, se sim, apenas aumenta sua quantidade, senão faz o mesmo procurando um espaço vazio, colocando o item novo nele. Em ambos, atualiza a interface para mostrar a mudança e retorna ‘true’, confirmando que o item foi adicionado.
Se não houver nenhum espaço pro item novo, retorna que a adição dele falhou.

UseItem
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
        return false;
    }
```
Procura se um dos itens no inventário é o item necessário pelo nome e, ao achar, tira a quantidade utilizada na ação e, se usar toda a quantidade do item, remove ele do inventário.


UpdateInventoryUI
Chamado sempre que há alguma alteração no inventário, para que ela apareça na interface

```csharp
    private void UpdateInventoryUI()
    {
        for (int i = 0; i < items.Length; i++) {
            if (items[i].itemAmount != 0)
            {
                itemAmounts[i].text = items[i].itemAmount.ToString();
            }
            else
            {
                // se a quantidade for 0 (item vazio), remove o número
                itemAmounts[i].text = "";
            }
                itemImages[i].GetComponent<Image>().sprite = items[i].itemIcon;
        }
    }
```
Passa por cada item, atualizando sua quantidade e imagem. O item vazio possui uma imagem completamente transparente, que não mostra nada.
Inventory
Controla as interações do jogador com os objetos do mundo. Deve ficar em um objeto vazio chamado “GameManager”, para que o jogador possa ser editado sem afetá-lo.

``csharp
    private LayerMask interactionLayer;
    public TextMeshProUGUI interactionMessage;
    public Transform mainCam; //câmera do jogador

    private bool hasInteractionMessage = false;
```
interactionLayer: camada com todos os objetos que possuem uma interação quando o jogador pressionar a tecla ‘R’
interactionMessage: texto na interface que aparece quando o jogador olha para ou interage com um objeto
hasInteractionMessage: 


A câmera atribuída ao jogador deve ter a tag “MainCamera” (padrão do Unity) e uma camada chamada “Interaction”  deve ser criada.

```csharp
    private void Start()
    {
        interactionLayer = LayerMask.GetMask("Interaction");
        mainCam = Camera.main.transform;

    }
```
Obtem a camada dos objetos com interação pelo nome e a câmera do jogador pela câmera com a tag “MainCamera”

Interact e DisplayMessage
Mostram uma mensagem na tela quando o jogador olha para um objeto com interação e, em alguns casos, após ele realizar a ação, também chamando o método de ação do objeto quando o jogador aperta E

```csharp
    private void Interact()
    {
        if (Physics.Raycast(mainCam.position, mainCam.forward, out RaycastHit interactRay, 20f, interactionLayer, QueryTriggerInteraction.Collide)
        && interactRay.collider.gameObject.TryGetComponent<IPlayerInteraction>(out IPlayerInteraction itemScript))
        {
            if (Input.GetKeyDown(KeyCode.E))
            {
                StartCoroutine(DisplayMessage(itemScript, itemScript.Interaction()));
                
                return;
            }
            if (!hasInteractionMessage)
            {
                interactionMessage.text = itemScript.LookMessage();
            }               
        }
        else if (!hasInteractionMessage)
        {
            interactionMessage.text = "";
        }
    }

```
Usa um raycast que busca um objeto na camada de interações que contenha um script herdando da interface ‘IPlayerInteraction’, mostrando uma mensagem que indica como o jogador pode acioná-lo. 
Caso esteja mostrando uma mensagem de interação, que fica na tela mesmo quando o jogador não olha o objeto, ‘hasInteractionMessage’ é verdadeiro, impedindo que a mensagem seja apagada ou substituída pela outra mensagem


```csharp
    IEnumerator DisplayMessage(IPlayerInteraction itemScript, bool interactionCompleted)
    {
        //mostra a mensagem por 4 segundos e depois apaga ela
        hasInteractionMessage = true;
        interactionMessage.text = itemScript.InteractionMessage(interactionCompleted);
        yield return new WaitForSeconds(4f);
        interactionMessage.text = "";
        hasInteractionMessage = false;
    }

```
Quando o jogador pressionar E, realiza a ação do objeto e mostra o texto correspondente por alguns segundos. Enquanto mostra a mensagem, ‘hasInteractionMessage’ é verdadeiro


Interactable
Classe abstrata (não é instanciada) com atributos e métodos para os objetos com interação

```csharp
public abstract class Interactable : MonoBehaviour
{
    [SerializeField] protected string actionMessage;
    [SerializeField] protected string lookMessage;
    [SerializeField] protected string failMessage;

    [SerializeField] protected bool destroyObj;
    // guarda se o objeto já realizou sua ação
    public bool WasUsed;

    //identificador para salvar o estado do objeto
    public string InteractableId;

    public abstract void LoadUsed();
}
```
actionMessage: mensagem que aparece quando o jogador aperta ‘R’ e o objeto realiza sua ação
lookMessage: mensagem que aparece enquanto o jogador olha para o objeto sem interagir, indicando como ele deve usar o objeto
failMessage: aparece caso a interação falhe (o jogador não possui o item necessário, por exemplo)
destroyObj: se verdadeira, o objeto é destruído quando o jogador interage
wasUsed: usada para salvar se o objeto já realizou sua função
InteractableId: id do objeto no arquivo de salvamento, correspondente aos dados salvo dele.
LoadUsed(): método abstrato (pode ser sobrescrito e reutilizado por outras classes) que carrega o objeto como se já tivesse sido interagido após a troca de cena. Caso haja uma animação ou efeito sonoro, pode realizar a ação sem tocá-los. É diferente para cada objeto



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
