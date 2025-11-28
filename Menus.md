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
        SaveControl.savedSceneName = ("Residencial");
        SaveControl.playerPosition = (startPosition);
        SceneManager.LoadScene("Residencial");
    }

```
Invocado ao pressionar o botão de jogo novo. Reinicia os atributos para seu valor padrão e carrega a cena inicial

```csharp 
    public void LoadGame()
    {
        saveScript.LoadGameData();
        SceneManager.LoadScene(SaveControl.savedSceneName);
    }
```
Pega os dados do arquivo de salvamento, carregando eles
Inicia o jogador para a cena onde ele salvou pela última vez

```csharp
    public void QuitGame()
    {
        PlayerPrefs.Save();
        Application.Quit();
    }

Fecha o jogo



PauseController

```csharp
    public static bool IsPaused { get; private set; } = false;

    public static void SetPause(bool pause)
    {
        IsPaused = pause;
    }

    private void Awake()
    {
        SetPause(false);
    }

```

Sempre que o jogador abre algo no menu (incluindo as interfaces de interações), o jogo é pausado, impedindo com que ele se mova.

