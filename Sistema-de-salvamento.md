Save Data
Classe contendo todos os atributos do jogo que serão salvos, como o conteúdo do inventário, a cena onde o jogador está e sua posição nela.

```csharp
public class SaveData
{
    public Vector3 savedPosition; //posição do jogador quando ele salvou
    public string savedScene; //cena onde o jogo foi salvo

     //guarda todos os objetos que já realizaram uma ação
    public List<ObjectInteractionData> saveObjectData;

    public List<InventoryData> savedInventory = new();

}

```
É usada apenas para armazenar informações, então não herda de monobehaviour e não é instanciada. Ela não realiza ação própria, sendo apenas chamada por outros scripts.
As listas ‘saveObjectData e savedInventory’ contém classes que em si guardam múltiplos valores, ou seja, cada objeto da lista guarda vários atributos.

ObjectInteractionData e InventoryData
Usadas para conter dados salvos do inventário e dos objetos das cenas

```csharp
[System.Serializable]
public class ObjectInteractionData
{
    public string objectId;
    public bool wasUsed;
}

[System.Serializable]
public class InventoryData
{
    public int itemId;
    public int itemAmount;
}

```

Possuem o atributo System.Serializable, que indica que a classe pode ser serializada, onde ela e seus atributos podem ser transformados para um formato de armazenamento de dados como XML ou, no caso, Json.
‘ObjectInteractionData’: guarda dados usados para recarregar objetos de uma cena após serem alterados pelo jogador. Os dados são atribuídos pelo id do objeto.
‘InventoryData’: guarda os ids de cada item no inventário e a quantidade que o jogador tinha, para recuperá-los no carregamento pela lista de itens.
SaveControl
Classe que salva os dados em um arquivo json e contém alguns atributos gerais para o salvamento (a cena e a posição do jogador). É atribuído ao objeto ‘SaveController’, que deve estar presente em todas as cenas.

```csharp
    // dados padrão do jogo, sem nada salvo
    [SerializeField] private DefaultData defaultData;

    private string saveFile; //o caminho do arquivo de salvamento
    public static Vector3 playerPosition; //posição do jogador quando ele salvou
    public static string savedSceneName; //cena onde o jogo foi salvo

    //todos os objetos com uma interação, cujo estado pode ser alterado e salvo
    private static Interactable[] interactables; 

```

```csharp
    void Start()
    {
        //encontra o arquivo com as informações salvas 
        saveFile = Path.Combine(Application.persistentDataPath, "GameSave.json");

        //pega todos os objetos com o script para interação
        interactables = FindObjectsByType<Interactable>(FindObjectsSortMode.None);

        LoadGameData();

    }
```
Na inicialização, encontra o arquivo com os dados salvos e os objetos com informação que pode estar salva e tenta carregá-los

```csharp
    public void SaveGameData()
    {

        SaveData saveData = new()
        {
            //salva a posição do ponto de salvamento
            savedPosition = playerPosition,

            //salva a cena onde ocorreu o salvamento
            savedScene = savedSceneName,

            saveObjectData = GetObjectData(),

            savedInventory = SaveInventory()
        };
        File.WriteAllText(saveFile, JsonUtility.ToJson(saveData, true)); 
    }

```
Cria uma instância nova da classe com os atributos a serem salvos (alguns criados por métodos explicados abaixo) e escreve seu conteúdo em um arquivo json (o segundo parâmetro em ‘JsonUtility.ToJson(saveData, true)’ formata o json com indentação para melhor leitura)


Obtém os atributos a serem salvos de todos os objetos

```csharp
   private List<ObjectInteractionData> SaveObjectData()
   {
       List<ObjectInteractionData> ObjectStates = new();

       if (interactables != null)
       {
           
           foreach (Interactable interactable in interactables)
           {
               ObjectInteractionData objectInteractionData = new()
               {
                   //para cada objeto salvo, cria uma instância da classe com os dados salvos
                   objectId = interactable.InteractableId,
                   wasUsed = interactable.WasUsed,
               };

               //adiciona essa instância a uma lista, que se torna uma lista de objetos no json
               ObjectStates.Add(objectInteractionData);
           }
       }
       return ObjectStates;
   }
```
Verifica se existe algum objeto para salvar na cena e, para cada objeto, cria uma instância da classe ObjectInteraction que será salva, com os atributos correspondente como um objeto dentro de uma lista


```csharp
    private List<InventoryData> SaveInventory()
    {
        List<InventoryData> savedList = new();

        for (int i = 0; i < InventoryControl.items.Length; i++)
        {
            if (InventoryControl.items[i] != null)
            {
                InventoryData inventoryData = new()
                {
                    itemId = InventoryControl.items[i].id,
                    itemAmount = InventoryControl.items[i].itemAmount,
                };
                savedList.Add(inventoryData);
            }
            else
            {
                // se o inventário não tiver nada salvo, salva ele só com o item vazio
                InventoryData inventoryData = new()
                {
                    itemId = defaultData.defaultItems[0].id,
                    itemAmount = defaultData.defaultItems[0].itemAmount,
                };
                savedList.Add(inventoryData);
            }
     
        }
        return savedList;
    }
```

Salva o id e quantidade cada item no inventário em uma instância da classe inventoryData, dentro de uma lista pra o json. Os outros dados do item não são salvos, pois serão acessados pelo id na lista com todos os items no objeto “DefaultData”.


```csharp
    public void LoadGameData()
    {
        if (File.Exists(saveFile))
        {
            SaveData saveData = JsonUtility.FromJson<SaveData>(File.ReadAllText(saveFile));

            playerPosition = saveData.savedPosition;
            savedSceneName = saveData.savedScene;

            LoadObjectStates(saveData.saveObjectData);

            LoadInventory(saveData.savedInventory);
        }
        else
        {
            SaveGameData(); // se não houver arquivo salvo(jogo aberto pela primeira vez) salva os dados padrão
        }
    }
```
Recebe as informações salvas e atualiza os atributos correspondentes na cena


```csharp
    private void LoadObjectStates(List<ObjectInteractionData> ObjectStates)
    {
        foreach(Interactable interactable in interactables)
        {
            ObjectInteractionData objData = ObjectStates.FirstOrDefault(c => c.objectId == interactable.InteractableId);

                // se houver algo salvo, atribui os valores salvo ao objeto
                // e chama sua função de carregamento
                interactable.WasUsed = objData.wasUsed;
                if (interactable.WasUsed)
                {
                    interactable.LoadUsed();
            }
        }
    }
```
Para cada objeto encontrado, busca se existe algum dado salvo com seu id. Então, passa esses dados pro objeto e, caso ele esteja salvo em um estado usado, chama o método do objeto que faz isso.

```csharp
ObjectStates.FirstOrDefault(c => c.objectId == interactable.InteractableId);
```
Esse método, que retorna o primeiro dado que satisfaz certa condição (sendo possuir o id do objeto sendo carregado), utiliza uma função lambda, que é um modo simplificado de criar uma função com loop for. ‘c’ representa um elemento ‘ObjectInteractionData’ na lista, cujo id é comparado com o id do objeto da lista ‘interactables’ sendo analisado.

```csharp
    private void LoadInventory(List<InventoryData> data)
    {
        //pega a lista no arquivo de salvamento
        for (int i = 0; i < InventoryControl.items.Length; i++)
        {
            //cria um instância e a coloca no inventário para não alterar o original
            InventoryControl.items[i] = ScriptableObject.Instantiate(defaultData.defaultItems[data[i].itemId]);
            InventoryControl.items[i].itemAmount = data[i].itemAmount;
        }
    }
```

Pega cada objeto salvo e passa seus dados para o espaço correspondente no inventário


```csharp
    public void RewriteSave()
    {
        savedSceneName = defaultData.startSceneName;
        playerPosition = defaultData.startPosition;

        SaveData saveData = new()
        {
            //salva a posição do ponto de salvamento
            savedPosition = defaultData.startPosition,

            //salva a cena onde ocorreu o salvamento
            savedScene = defaultData.startSceneName,



            saveObjectData = new(),

            savedInventory = EmptyInventory()


        };
        File.WriteAllText(saveFile, JsonUtility.ToJson(saveData, true));
    }
```
Quando um jogo novo é começado, troca os dados salvos pelos valores padrão, esvazia a lista de objetos salvos e reinicia o inventário contendo apenas espaços vazios.

```csharp
    private List<InventoryData> EmptyInventory()
    {
        //no arquivo de salvamento, salva um inventário com as informações do item vazio
        List<InventoryData> inventoryDatas = new();
        for (int i = 0; i < 5; i++)
        {
            InventoryData data = new();
            InventoryControl.items[i] = defaultData.defaultItems[0];
            data.itemAmount = defaultData.defaultItems[0].itemAmount;
            data.itemId = defaultData.defaultItems[0].id;
        }
        return inventoryDatas;
    }
```
Cria 5 objetos de itens salvos no arquivo, todos com os dados de um espaço vazio, ou seja, sem item.

# DefaultData
ScriptableObject com informações inicias de items, posição do jogador e cenas

```csharp
public class DefaultData : ScriptableObject
{
    public string startSceneName;
    public string startPosition;

    public InventoryItem[] defaultItems;
}
```

Esses dados são usados quando um jogo novo é iniciado ou para buscar os items para carregar o inventário


GlobalUtility
Classe simples, no momento apenas usada para criar um id para cada objeto por um método estático, que pode ser acessado por qualquer script sem necessitar de instanciação.

```csharp
public static class GlobalUtility
{
    public static string CreateObjectId(GameObject obj)
    {
        //cria um id único para cada objeto com sua posição
        return $"{obj.name}_{obj.transform.position.x}_{obj.transform.position.z}";
    }
}
```
O método é chamado pelo objeto que recebe o id, retornando este como uma string. O id é baseado na posição do objeto, para que não se repita entre objetos.


GameSaver
Fica nos objetos com função de salvar o jogo com a interação. Precisa receber o script SaveControl pelo inspector e possuir apenas um objeto filho (de preferência vazio), cuja posição é onde o jogador retornará quando carregar um jogo salvo.

```csharp
    private static string saveLookMessage = "Aperte R para salvar o jogo";
    private static string saveMessage = "Jogo Salvo";

    [SerializeField] private SaveControl saveControl;

    [SerializeField] private Vector3 savePoint;
```
Como outros objetos com uma interação, possui uma mensagem que aparece quando o jogador olha para ele, indicando a tecla que o aciona e outra que aparece ao realizar a ação(salvar o jogo)

```csharp
    void Start()
    {
        savePoint = gameObject.transform.GetChild(0).position;
    }

    public bool Interaction()
    {  
        SaveControl.savedSceneName = SceneManager.GetActiveScene().name;
        SaveControl.playerPosition = savePoint;

        saveControl.SaveGameData();
        return true;
    }
```
Pega a posição do objeto filho pelo seu transform e, quando o jogador aperta ‘R’, passa esse valor e a cena atual para o script de salvamento, salvando o jogo.

