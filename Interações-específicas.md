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

# Painel da porta da delegacia
Scripts que controlam a interação com o painel na cena e o painel da interface onde o jogador digita uma senha.

## ShowKeypad
Com a interação do jogador, mostra e fecha o painel onde o jogador deve digitar a senha e permite com que ele entre na delegacia, ativando a interação da porta quando ele acertar a senha. Herda da classe InterfaceInteraction e da interface IPlayerInteraction para os métodos de interação.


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

## DoorPassword
Controla o painel da interface onde o jogador digita a senha

### Atributos

```csharp
using System.Collections;
using System.Security.Cryptography;
using TMPro;
using UnityEngine;

public class DoorPassword : MonoBehaviour
{

    [SerializeField] private GameObject display;
    static TextMeshProUGUI[] displayPassword;
    protected static int nextDigit = 0;
     private string[] password = new string[] { string.Empty, string.Empty, "", "" };
    [SerializeField] private string[] correctPassword = new string[] { "1", "3", "4", "9" };

    public ShowKeypad creatorScript;

```
- display: o objeto contendo todo o painel na interface.
- displayPassword: caixas de texto que mostram os números digitados pelo jogador.
- nextDigit: o índice do próximo dígito que será inserido na senha.
- correctPassword: os valores corretos da senha a ser digitada.

### Start
Chamado logo quando o painel é instanciado na interface

```csharp
    void Start()
    {
        Cursor.lockState = CursorLockMode.Confined;
        Cursor.visible = true;
        PauseController.SetPause(true);
        displayPassword = gameObject.GetComponentsInChildren<TextMeshProUGUI>();
        nextDigit = 0;
        displayPassword[0].text = "_";
        creatorScript.objectVisible = true;
        Debug.Log(creatorScript);
    }
```
- Pausa o jogo pelo 'PauseController'
- Pega os textos no visor do painel nos objetos filho do objeto com o script
- Inicia a senha no primeiro dígito
- Coloca um 'underline' no visor para indicar o primeiro dígito
- Marca o objeto como visível para o 'ShowKeypad' que criou a instância.

### Update

```csharp
    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.E) && creatorScript.CanClose)
        {
            Debug.Log(creatorScript);
            CloseDisplay();            
        }
    }
```
Quando o jogador apertar E, se o tempo para fechar o elemento da interface passou e fecha o painel na interface

### ConfirmPassword

```csharp
    public void ConfirmPassword()
    {
        for (int i = 0; i < password.Length; i++)
        {
            if (displayPassword[i].text != correctPassword[i])
            {
                StartCoroutine(ErrorMessage()); 
                nextDigit = 0;
                password[nextDigit] = "_";
                return;

            }
        }
        OpenDoor();
        creatorScript.WasUsed = true;        
        StartCoroutine(CorrectPassword());

    }


    IEnumerator ErrorMessage()
    {
        displayPassword[0].text = "E ";
        displayPassword[1].text = "R ";
        displayPassword[2].text = "R ";
        displayPassword[3].text = "O";
        yield return new WaitForSeconds(2f);
        displayPassword[0].text = "_";
        displayPassword[1].text = string.Empty;
        displayPassword[2].text = string.Empty;
        displayPassword[3].text = string.Empty;
    }

    IEnumerator CorrectPassword()
    {
        yield return new WaitForSeconds(2f);
        CloseDisplay();
        creatorScript.UnlockDoors();
        Destroy(creatorScript);
    }
```
Quando o jogador pressionar o botão verde do painel, checa se cada dígito inserido corresponde ao dígito da senha correta. Se a senha está errada, mostra uma mensagem no painel por 2 segundos, se for correta, fecha o painel da interface, abre as portas e marca o objeto como utilizado.

### DeletePassword

```csharp
    public void DeletePassword()
    {
        password = new string[] { string.Empty, string.Empty, string.Empty, string.Empty };
        for (int i = 0; i < displayPassword.Length; i++)
        {
            displayPassword[i].text = string.Join("", password);
        }
        nextDigit = 0;
        displayPassword[0].text = "_";
    }
```
Quando o jogador aperta o botão vermelho, remove a senha que ele digitou e apaga os textos na interface.

### OpenDoor

```csharp
    void OpenDoor()
    {
        for (int i = 0; i < password.Length; i++)
        {
            displayPassword[i].color = Color.green;
        }       
    }
```
Deixa os números do painel na cor verde, indicando que a senha é correta.

### ClickNumber

```csharp
    public void ClickNumber(string KeyNumber)
    {

        password[nextDigit] = KeyNumber;
        displayPassword[nextDigit].text = KeyNumber;
        for (int i = 0; i < password.Length; i++)
        {
            password[i] = displayPassword[i].text;
        }
        if (nextDigit < 3)
        {
            nextDigit += 1;

            displayPassword[nextDigit].text = "_";
        }

    }
```
Adiciona um número à senha, atualizando o índice do próximo valor.

```csharp
    void CloseDisplay()
    {
        creatorScript.SwitchCanvas();
        Destroy(display);
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
        creatorScript.objectVisible = false;
        PauseController.SetPause(false);
        creatorScript.enabled = true;
    }
```
Troca os canvas, retornando para o canvas principal, atualiza o atributo no script de interação e o habilita denovo para que o painel possa ser aberto novamente 

### PasswordButton
Quando um botão numérico é clicado, adiciona o número dele à senha

```csharp
public class PasswordButton : DoorPassword
{
    TextMeshProUGUI keyNumber;
   
    void Start()
    {
        keyNumber = gameObject.GetComponentInChildren<TextMeshProUGUI>();
    }

    public void Click()
    {
        ClickNumber(keyNumber.text);
    }
}
```

## ShowPages
Mostra um bilhete na tela quando o jogador interage

### Update

```csharp
    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.E) && CanClose)
        {
            SwitchCanvas();
            Destroy(objectInstance);
            Destroy(gameObject);
        }
    }
```
Quando a página estiver na tela e depois do tempo para fechar, volta pro canvas principal e remove o bilhete na interface e na cena.

# SceneChangeInteraction
Manda o jogador para a próxima cena com a interação

## Atributos

```csharp
public class SceneChangeInteraction : Interactable, IPlayerInteraction
{
    [SerializeField] string SceneName;
    [SerializeField] Vector3 newScenePosition;

    [SerializeField] SaveControl saveControl;

```
- SceneName: nome da cena que vai ser carregada
- newScenePosition: onde o jogador começa na próxima cena

## Interaction

```csharp
    public bool Interaction()
    {
        ScenePositionControl.sceneStartPosition = newScenePosition;

        saveControl.SaveGameData();
        SceneManager.LoadScene(SceneName);

        return true;
    }
```
Atualiza os valores para salvamento e posição na próxima cena e carrega ela.

# Geradores na cena residencial e do parque

## Generator (classe mãe)
Herda de [ItemUse]() pois requere o item gasolina e a interface de interação

### Atributos

```csharp
using System.Collections;
using TMPro;
using UnityEngine;

public class Generators : ItemUse
{
    public PlayerMove PlayerMoveScript;
    public UICleaner UICleanerScript;
    public Animator PlayerAnimator;

    public TMP_Text ValueText;

    protected float MaxGas, ActualGas;
    [SerializeField] protected bool CanCharge;

    public UnityEngine.UI.Slider gasSlider;

    [SerializeField] protected Transform lockPlayerPosition;

```
- ValueText: texto que aparece na frente do gerador, mostrando sua carga
- MaxGas: valor de gasolina necessário para ativar
- ActualGas: valor de gasolina sendo inserido
- gasSlider: barra na frente do gerador mostrando sua carga
- lockPlayerPosition: posição na qual o jogador fica travado enquanto usa o gerador

### StartGenerator
Chamado no método Start dos gerador, atribui alguns valores iniciais
```csharp

    protected void StartGenerator()
    {
        GameObject UICleanerRef = GameObject.FindGameObjectWithTag("UICleaner");
        if (UICleanerRef != null)
        {
            UICleanerScript = UICleanerRef.GetComponent<UICleaner>();
        }
        MaxGas = 100;
        gasSlider.maxValue = MaxGas;

        ActualGas = 0;
        gasSlider.value = ActualGas;


        ValueText.text = "" + ActualGas;
    }
```
### GeneratorCollision
Chamado quando o jogador interage com o gerador

```csharp

    protected void GeneratorCollision()
    {
        PlayerAnimator.SetBool("UseGerator", true);
        UICleanerScript.ControlAnimations(PlayerAnimator, true, "UseGerator");
        UICleanerScript.ControlAnimations(PlayerAnimator, false, "Walk", "Run", "Normal_Idle");

        PlayerMoveScript.freeze = true;

        CanCharge = true;

    }

```
Inicia a animação para usar o gerador e congela o jogador

### Charge

```csharp
    protected void Charge(float amount)
    {
        ValueText.text = "" + ActualGas;
        gasSlider.value = ActualGas;
        if (ActualGas < MaxGas)
        {
            PlayerAnimator.gameObject.transform.SetPositionAndRotation(lockPlayerPosition.position, new Quaternion(0, 0.999783337f, 0, -0.020817453f));
            ActualGas += amount;
        }
        else if (ActualGas >= MaxGas)
        {
            ActualGas = 100;
            WasUsed = true;
            LoadUsed();
            CanCharge = false;
            UICleanerScript.ControlAnimations(PlayerAnimator, false, "UseGerator");
            UICleanerScript.ControlAnimations(PlayerAnimator, true, "Normal_Idle");
            PlayerMoveScript.freeze = false;
        }
    }

``` 
Adiciona uma quantidade ao valor de carga do gerador e coloca ele na posição para usá-lo, rotacionando ele para que esteja virado para o gerador.
Quando a carga estiver completa, termina a animação de uso do gerador e permite o movimento do jogador.


## Residential/ParkGenerator
Ambos herdam de Generator e são instâncias nos objetos dos geradores. A única diferença entre elas é a ação realizada ao carregar

<h4>ResidentialGenerator</h4>

```csharp
    [SerializeField] private BoxCollider KeypadCollider;


public override void LoadUsed()
    {
        base.LoadUsed();
        KeypadCollider.enabled  = true;
    }
```
Habilita o colisões do painel para que o jogador interaga com ele.

<h4>ParkGenerator</h4>

```csharp
    //Script para ligar os holofotes na frente do laboratório
    [SerializeField] ActivateLights 
activateLights;

    public override void LoadUsed()
    {
        base.LoadUsed();
        ActivateLights.generatorActive = true;
        if (ActivateLights.fuseActive)
        {
            activateLights.ActivateLoaded();
        }
    }
```
Se os fusíveis e o próprio gerador estiverem ativos, liga os holofotes sem cutscene.

# FuseActivation
Junto com o gerador, desbloqueia a entrada do laboratório quando o jogador carregar o gerador e utilizar dois fusíveis

## Atributos

```csharp
public class FuseActivation : ItemUse, IPlayerInteraction
{
    [SerializeField] private PlayerMove player;
    [SerializeField] private Gerador GeneratorCheck;

    [SerializeField] private ActivateLights activateLights;

```

## Interaction

```csharp
    new public bool Interaction()
    {

            if (ActivateLights.generatorActive)
            {
                activateLights.StartCutscene();
            }
     }
```
Quando o jogador usar os itens, verifica se o gerador foi ativado e aciona a cutscene.

# ActivateLights
Script que abre o caminho para o laboratório com uma cutscene

## Atributos

```csharp
public class ActivateLights : MonoBehaviour
{

    [SerializeField] private Light[] spotlights = new Light[2];
    [SerializeField] private GameObject[] lightCameras = new GameObject[2];

    [SerializeField] private GameObject[] deactivateObjects;
    public static bool generatorActive;
    public static bool fuseActive;

    [SerializeField] private GameObject[] removeObstacles;

    private int currentCamera = 0;

    [SerializeField] private SoundManager soundManager;
    [SerializeField] private AudioClip activateSound;
```
- spotlights: a luz dos holofotes ativados na cutscene
- lightCamera: as câmeras usadas na cutscene
- deactivateObjects: objetos que precisam ser desativados durante a cutscene
- removeObstacles: objetos de lodo que bloqueiam a entrada do laboratório 
- currentCamera: índice da câmera ativa na cutscene
-activateSound: som do holofote ligando

## StartCutscene

```csharp
    public void StartCutscene()
    {
        for(int i = 0; i < deactivateObjects.Length; i++)
        {
            deactivateObjects[i].SetActive(false);
        }
        PauseController.SetPause(true);


        lightCameras[currentCamera].SetActive(true);
        StartCoroutine(CameraChangeDelay());
    }
```
Desativa a câmera 

    IEnumerator CameraChangeDelay()
    {
        StartCoroutine(LightActivation());

        yield return new WaitForSeconds(3f);
        lightCameras[currentCamera].SetActive(false);
        currentCamera += 1;
        lightCameras[currentCamera].SetActive(true);
        StartCoroutine(LightActivation());
        yield return new WaitForSeconds(3f);
        PauseController.SetPause(false);
        for (int i = 0; i < deactivateObjects.Length; i++)
        {
            deactivateObjects[i].SetActive(true);
        }
        for(int i = 0;i < removeObstacles.Length; i++)
        {
            removeObstacles[i].SetActive(false);
        }
    }

    IEnumerator LightActivation()
    {
        yield return new WaitForSeconds(1f);
        spotlights[currentCamera].enabled = true;
        soundManager.PlayAudio(soundManager.SoundEffectSource, activateSound, false, 1f);
    }

}
```

# ParkEntranceItem
Abre o portão do parque quando o jogador usa uma chave.

## Atributos

```csharp
public class ParkEntranceItem : ItemUse, IPlayerInteraction
{
    [SerializeField] private HingeJoint door1joint;
    [SerializeField] private HingeJoint door2joint;
    [SerializeField] private Rigidbody door1body;
    [SerializeField] private Rigidbody door2body;
    [SerializeField] private GameObject entryBlock;
```
EntryBlock: colisor que impede o jogador de passar pelo portão.

## LoadUsed

```csharp
    public override void LoadUsed()
    {
        base.LoadUsed();
        door1body.freezeRotation = false;
        door2body.freezeRotation = false;
        door1joint.useMotor = true;
        door2joint.useMotor = true;
        Destroy(entryBlock);
    }
```
Permite a rotação dos portões, liga os motores que os abrem e remove o bloqueio da entrada.

 
