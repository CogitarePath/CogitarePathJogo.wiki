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
keyNumber: o elemento de texto da interf