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
        //substitui os dados salvos pelo padrão

        //salva o arquivo com o padrão
        saveScript.RewriteSave();

        saveScript.SaveGameData();

        SceneManager.LoadScene(SaveControl.savedSceneName);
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
        Application.Quit();
    }

Fecha o jogo



# PauseController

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

# MenuControl
Gerencia o menu de pausa do jogo, que é aberto ao pressionar TAB.

- lista dos prefabs das páginas no jogo

```csharp

```

## Update
Quando o jogador pressiona TAB, ativa o objeto do menu na interface

## Quit e sla
Chamados por botões do menu, retomam o jogo e retornam para o menu inicial, respectivamente.

## Page
Instancia na tela a página cujo botão foi clicado



