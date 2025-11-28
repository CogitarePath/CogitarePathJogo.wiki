# InterfaceInteraction
Classe que herda de ‘Interactable’ e serve a mesma função, com método e atributos adicionais para serem utilizados em todos as interações que involvem um elemento visual na interface

```csharp
    [SerializeField] protected GameObject objectInstance;
    [SerializeField] protected GameObject UIElementPrefab;
    [SerializeField] protected GameObject MainCanvas;
    [SerializeField] protected GameObject InteractionCanvas;

```
- UIElementPrefab: um prefab do objeto que aparecerá na interface do jogador após a interação
- objectInstace: a instância do prefab que está na tela
- MainCanvas e InteractionCanvas: cada cena possui dois canvas, um com elemento permanentes, como a interface do inventário e as barras de vida e sanidade, enquanto o outro fica normalmente desabilitado e conterá os prefabs instanciados nessas interações.

```csharp
    static protected bool canvasSwitched;
    public bool CanClose = false;
```  

- cavasSwitched: controla se o canvas ativo é o principal (valor falso) ou o de interação (valor verdadeiro
- canClose: verifica se o objeto na interface pode ser “fechado” (ou removido da tela)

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

# ShowKeypad
Com a interação do jogador, mostra e fecha o painel onde o jogador deve digitar a senha e permite com que ele entre na delegacia, ativando a interação da porta quando ele entrar. Herda da classe InterfaceInteraction e da interface IPlayerInteraction para os métodos de interação.


## Atributos
```csharp
public class ShowKeypad : InterfaceInteraction, IPlayerInteraction
{
    DoorPassword generatedScript;
    public bool objectVisible = false;

    private Rigidbody doorBody;
    private HingeJoint doorHinge;

    private GameObject interactDoor;
```
generatedScript: o script DoorPassword do prefab do painel instanciado.
objectVisible: verifica se existe uma instância do painel visível na sala.
doorBody/doorHinge: o rigidbody/HingeJoint da porta que será aberta.
interactDoor: o objeto contendo o colisor com a interação para entrar na delegacia.

## Método Start

```csharp
    void Start()
    {
        if(!objectVisible){
            lookMessage = "Digitar Senha (Aperte E)";
            actionMessage = lookMessage;
        }
        InteractableId = GlobalUtility.CreateObjectId(gameObject);

        doorBody = GetComponentInChildren<Rigidbody>();
        doorHinge = GetComponentInChildren<HingeJoint>();
        
        doorBody.freezeRotation = true;

        interactDoor = GetComponentInChildren<SceneChangeInteraction>().gameObject;
    }
```
Cria o id para salvar o estado do objeto, obtém os componentes para mover a porta e congela seu RigidBody para que ela não se mova.

## Método Interaction

```csharp
public bool Interaction()
    {
        if (objectVisible)
        {
            return true;
        }
```
Se o painel já estiver na tela, não faz nada.

```csharp
        else
        {
            SwitchCanvas();
            objectInstance = Instantiate(UIElementPrefab, InteractionCanvas.transform);
            generatedScript = objectInstance.GetComponentInChildren<DoorPassword>();

            generatedScript.creatorScript = this;
            StartCoroutine(Delay(0.2f));
            this.enabled = false;

            return true;
        }
            
    }
```
Se o painel não estiver na tela, chama o método para trocar o canvas ativo, ativando o canvas de objetos interativos. Cria uma instância do painel, atribuindo seu valor a 'ObjectInstance' e seu script 'DoorPassword' a 'GeneratedScript'. Atribui a si mesmo como valor de 'creatorScript' do prefab e se desabilita para que o jogador não chame o método de interação enquanto o painel já esta na tela.

## Unlock Doors
Permite que o jogador entre na delegacia, abrindo uma das portas visualmente.

```csharp
    public void UnlockDoors()
    {
        doorBody.freezeRotation = false;
        doorHinge.useMotor = true;
        interactDoor.GetComponent<BoxCollider>().enabled = true;
    }
```
Permite a rotação do rigidbody da porta e ativa o motor do HingeJoint, que a move. Habilita o colisor com interação que permite o jogador entrar na delegacia.


