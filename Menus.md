# StartGame
Script com os métodos de inicialização do jogo. Deve ser instanciado na cena do menu principal no objeto ‘Buttons, que contém os botões deste menu.

```csharp
    [SerializeField] SaveControl saveScript;
```
- saveScript: referência ao script de salvamento que deve estar no objeto ‘SaveController’. Atribuir no inspector

```csharp
    void Start()
    {
        Cursor.lockState = CursorLockMode.Confined;
        Cursor.visible = true;
    }

```
Permite com que o cursor seja movido dentro da tela e fique visível.

```csharp
    public void NewGame()
    {
        Flashlight.battery = 100f;

        saveScript.RewriteSave();

        saveScript.SaveGameData();

        SceneManager.LoadScene(SaveControl.savedSceneName);
        ScenePositionControl.sceneStartPosition = SaveControl.playerPosition;

        SaveControl.savedSceneName = "AreaResidencial";
    }
```
Invocado ao pressionar o botão de jogo novo. Reinicia os atributos para seu valor padrão e carrega a cena inicial.

```csharp 
    public void LoadGame()
    {
        // envia para a cena e posição onde o jogador salvou o jogo
        SceneManager.LoadScene(SaveControl.savedSceneName);
        ScenePositionControl.sceneStartPosition = SaveControl.playerPosition;
    }
```
Pega os dados do arquivo de salvamento, carregando eles
Inicia o jogador para a cena onde ele salvou pela última vez

```csharp
    public void Options(string SceneName)
    {
        SceneManager.LoadSceneAsync(SceneName);
    }
```
Carrega a tela de informações do jogo

```csharp
    public void QuitGame()
    {
        Application.Quit();
    }
```

Fecha o jogo



# PauseController

```csharp
public class PauseController : MonoBehaviour
{
    public static PlayerMove player;


    public static bool IsPaused { get; private set; } = false;

    public static void SetPause(bool pause)
    {
        IsPaused = pause;
        player.freeze = IsPaused;
        if (pause)
        {
            Cursor.visible = true;
            Cursor.lockState = CursorLockMode.None;
        }
        else
        {
            Cursor.visible = false;
            Cursor.lockState = CursorLockMode.Locked;
        }
    }

```

Sempre que o jogador abre algo no menu (incluindo as interfaces de interações), o jogo é pausado, impedindo com que ele se mova e bloqueando ou habilitando o mouse.

## OnEnable

```csharp
    private void OnEnable()
    {
        gameObject.SetActive(true);
        player = GameObject.FindWithTag("Player").GetComponent<PlayerMove>();
        SetPause(false);
    }
```

Encontra o script do jogador e certifica que está ativo e o jogo não pausado.

# GameMenu
Gerencia o menu de pausa do jogo, que é aberto ao pressionar TAB.


```csharp
    [SerializeField] private GameObject Menu;

    bool MenuOpen;

    GameObject player;

    public static GameObject[] collectedPages = new GameObject[5];

    GameObject shownPage;

    Button[] buttons;
```

- Menu: o objeto do menu na interface
- MenuOpen: verifica se o menu está aberto
- collectedPages: lista dos prefabs dos bilhetes que o jogador achou
- shownPage: a página instanciada na tela
- buttons: os botões que mostram as páginas

## Awake/Update


```csharp
    private void Awake()
    {
        player = GameObject.FindWithTag("Player");
        GetComponent<PauseController>().enabled = true;
        buttons = GetComponentsInChildren<Button>();
    }
    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Tab))
        {
            Menu.SetActive(true);
            PauseController.SetPause(true);
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
            player.SetActive(false);
            MenuOpen = true;
        }

        if (MenuOpen && Input.GetKeyDown(KeyCode.E) && shownPage != null)
        {
            Destroy(shownPage);
            for (int i = 0; i < buttons.Length; i++)
            {
                buttons[i].enabled = true;
            }
        }
```
Quando o jogador pressiona TAB, ativa o objeto do menu na interface, pausando o jogo, habilitando controle do mouse e desativando o jogador para que ele não se mova com o menu aberto.
Se uma página estiver na tela com o menu aberto, ao apertar 'E', a página é removida e os botões reativados;

## BackToMain e CloseMenu
Chamados por botões do menu, retomam o jogo (também reabilitando o jogador) e retornam para o menu inicial, respectivamente.

```csharp
    public void BackToMain()
    {
        SceneManager.LoadScene("MenuInicial");
        PauseController.SetPause(false);
    }

    public void CloseMenu()
    {
        Menu.SetActive(false);
        PauseController.SetPause(false );
        player.SetActive(true);
        MenuOpen = false;
    }

## ShowPage
Instancia na tela a página cujo botão foi clicado, impedindo que outros botões sejam clicados

```csharp
    public void ShowPage(int page)
    {
        shownPage = Instantiate(collectedPages[page], Menu.transform);
        for (int i = 0; i < buttons.Length; i++)
        {
            buttons[i].enabled = false;
        }
    }
```


