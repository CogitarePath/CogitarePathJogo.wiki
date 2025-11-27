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

