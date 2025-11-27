# Painel para senha na entrada da delegacia

## ShowKeypad
Com a interação do jogador, mostra e fecha o painel onde o jogador deve digitar a senha e permite com que ele entre na delegacia, ativando a interação da porta quando ele entrar. Herda da classe InterfaceInteraction e da interface IPlayerInteraction para os métodos de interação.


### Atributos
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

### Método Start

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

### Método Interaction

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

### Unlock Doors
Permite que o jogador entre na delegacia, abrindo uma das portas


