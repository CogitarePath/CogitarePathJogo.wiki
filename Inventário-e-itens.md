## InventoryItem

```csharp
[CreateAssetMenu(fileName = "InventoryItem", menuName = "Scriptable Objects/InventoryItem")]
public class InventoryItem : ScriptableObject
{
    public string Itemname;
    public bool canGroup;
    public int amount;
}
```

ScriptableObject, um objeto para conter dados que pode ser instanciado com um asset para cada item.

## PlayerInteraction
<h3>Atributos</h3>

```csharp 
public static Inventory playerInventory;
```
Referência ao script do inventário para acessar a lista. Estático para ser igual em todas as classes que herdam

<h3>Start</h3>

```csharp
    void Start()
    {
        playerInventory = Camera.main.GetComponent<Inventory>();
    }
```
Pega o script pela câmera com a tag de câmera principal

<h3>Action</h3>

```csharp
    public abstract void Action();
```
Método abstrato para ser reutlizado pelas classes filho e chamado pelo script do jogador.

## Entrega de itens
Cada item pode ser obtido de forma diferente, então o script é apenas um padrão para ser usado nos outros.

```csharp
public class GiveKey : PlayerInteraction
```
A classe que entrega o item deve herdar da classe padrão para que todas tenham o método de interação com o jogador.

<h3>Atributos</h3>

```csharp
    public InventoryItem redKey;
    private GiveKey script;
```
O nome 'redKey' é apenas para exemplo, sendo o 'ScriptableObject' de um item que o jogador receberá. 
GiveKey é o próprio script (também pode ter outro nome para itens diferentes)

<h3>Start</h3>

```csharp
    void Start()
    {
        playerInventory = Camera.main.GetComponent<Inventory>();
        script = GetComponent<GiveKey>();
        redKey = Object.Instantiate(redKey);
    }
```
Pega o script que controla o inventário pela câmera com a tag 'MainCamera', atribui o próprio script a um atributo e instancia o item para ser reconhecido no script de usar itens.

<h3>Action</h3>

```csharp
    public override void Action()
    {
        GiveItem();
    }
```
Sobrescreve o método de mesmo nome da classe 'PlayerInteraction'. Isso permite que o mesmo método receba outra função, mas possa ser chamado pelo mesmo nome. Assim, como todos os itens terão esse método sobrescrito, ele pode ser chamado pelo jogador com todos.
Chama o método de ação específico do item.

```csharp
    public void GiveItem()
    {
        playerInventory.items.Add(redKey);
        Destroy(script);
    }
```
Adiciona o objeto correspondente ao item na lista do inventário e destrói a si mesmo para que o item não seja adicionado denovo.

## Uso de itens
<h3>Atributos</h3>

```csharp
    [SerializeField] InventoryItem itemNeeded;
    [SerializeField] InventoryItem inInventory;
    int amountNeeded;
```
<ul>
  <li>itemNeeded: objeto do item que o jogador precisa ter</li>
  <li>inInventory: item na lista do inventário para verificar se o jogador o tem</li>
  <li>amountNeeded: se for necessário mais de um item, a quantidade que será usada</li>
</ul>

<h3>Start</h3>

```csharp
    void Start()
    {
        itemNeeded = Object.Instantiate(itemNeeded);
    }
```
Instancia o item.

<h3>Action</h3>

```csharp
    public override void Action()
    {
        UseKey();
    }
```
Igualmente o script que entrega o item, sobrescreve o método padrão para que o script de interação referencie ambos.

<h3>Usekey</h3>

```csharp
 public void UseKey()
    {
        if(playerInventory.items.Contains(itemNeeded))
        {
            int ItemIndex = playerInventory.items.IndexOf(itemNeeded);
            inInventory = playerInventory.items[ItemIndex];
            inInventory.amount -= 1;
            if(inInventory.amount <= 0)
            {
                playerInventory.items.Remove(inInventory);
                Debug.Log("ficou sem");
            }
            Debug.Log("usou");
        }
        else
        {
            Debug.Log("n tem");
        }
    }
```
Busca se o o inventário contém uma instância do objeto no inventário. Se encontrar, encontra o index dele e atribui o objeto encontrado ao atributo 'inInventory'. Então diminui sua quantidade e, se ela acabar, remove o item.


## Inventory
Contém a lista de itens no inventário e o método de interação do jogador
<h3>Atributos</h3>

```csharp
    public List<InventoryItem> items = new();
    private LayerMask interaction;
```
<ul>
  <li>items: lista de objetos dos itens</li>
  <li>interaction: camada que o raycast usa para achar os objetos com interação</li>
</ul>

<h3>Start</h3>

```csharp
    void Start()
    {
        interaction = LayerMask.GetMask("Interaction");
    }
```
Pega a camada pelo nome

<h3>Update</h3>

```csharp
void Update()
{
    if(Physics.Raycast(transform.position, transform.forward, out RaycastHit get, 20f, interaction))
    {
        if (Input.GetKeyDown(KeyCode.R))
        {
            PlayerInteraction script = get.transform.gameObject.GetComponent<PlayerInteraction>();
            script.Action();
        }
    }
}
```
Faz um raycast na direção que o jogador está olhando, com alcance 20 na camada dos objetos interativos
Quando o jogador apertar 'R', pega o script base com o método de interação.
