# Setup
Lanterna: precisa de um objeto vazio que siga a direção e rotação da câmera. Nele, adiciona um componente "Light" e o script da lanterna. No inspector, coloque o script de controle da barra de sanidade e o objeto da ui correspondente a luz no ícone da lanterna. A imagem barra de bateria da UI deve ter o nome 'flashlight'
Luz UV: em um objeto com um 'collider' (pode ser o mesmo do outro script) que também siga a câmera, coloque o script e selecione o script da lantera no atributo.

## Lantern
Função esperada: ao clicar no botão esquerdo do mouse, a lanterna ativa com luz branca saindo da câmera e o ícone da lanterna na interface também fica com cor. Enquanto estivar assim, a barra na interface diminui com o tempo, baseado em um valor da bateria. Ao clicar no botão direito o ícone da interface e a luz ficam roxos, parando inimigos que entrem em um alcance. Nesse modo, a bateria dimnui mais. 
Quando a bateria acabar, a lanterna imediatamente apaga em ambas funções são desativadas.
  Script que controla as lanterna que serão encontradas pelo mapa ao serem adquiridas pelo jogador
  <br>
  ```csharp
    private Light lightComponent;
    [SerializeField] private float maxBattery = 100f;
    [SerializeField] private float battery = 100f;

    private float batteryUse;
    public Slider flashlightIcon;
    [SerializeField] private GameObject batteryUI;
    [SerializeField] private GameObject lightIcon;
    [SerializeField] private Color UVLight = new(0.6448423f, 0.3008188f, 0.9811321f);

    [SerializeField] private SanityBar sanityBar;

    public bool isOn, stunMode;

```
  <h3>Atributos</h3>
  <ul>
    <li>lightComponent: componente que é a luz da lanterna</li>
    <li>maxBattery: o valor máximo da bateria</li>
    <li>battery: valor atual da bateria</li>
    <li>batteryUse: quanto da bateria é perdido enquanto a lanterna é usada</li>
    <li>flashlightIcon: bateria da lanterna na interface</li>
    <li>UVlight: cor da luz da lanterna no modo UV (roxo)</li>
    <li>sanityBar: script que controla a sanidade do jogador</li>
    <li>isOn: se a lanterna está ligada ou não</li>
    <li>stunMode: se a lanterna está no modo UV ou não</li>
  </ul>

  <h3>Start</h3>
  
  ```csharp
    void Start()
    {
        lightComponent = GetComponent<Light>();
        flashlightIcon = GameObject.Find("flashlight").GetComponent<Slider>();

        flashlightIcon.maxValue = maxBattery;
        flashlightIcon.minValue = 0f;
    }
  ```
Coloca os valores máximo e mínimo da barra da lanterna correspondentes ao máximo da bateria e 0 e atribui os componentes da bateria na UI e na câmera

<h3>Update</h3>

```csharp
if (battery > 0)
        {
            if (Input.GetMouseButtonDown(0))
            {
                isOn = !isOn;
                SwitchLight();
            }
```
Enquanto houver bateria, sempre que o jogador clicar com o botão esquerdo do mouse (0), o estado da lanterna é invertido. '!' coloca o valor booleano como o oposto (verdadeiro vira falso). 

```csharp
if (isOn && Input.GetMouseButtonDown(1))
{
    stunMode = !stunMode;
    SwitchStun();
}
```
Se a lanterna estiver ligada e o botão direito do mouse for pressionado (1), inverte o estado do modo UV.

```csharp
            if (isOn)
            {
                battery -= batteryUse;
                flashlightIcon.value = battery;
                sanityBar.sanity = Mathf.Clamp(sanityBar.sanity += 0.05f, 0f, 100f);
                sanityBar.sliderSanity.value = sanityBar.sanity;
            }
```
Enquanto a lanterna estiver ligada, dimnui a bateria, aumenta a sanidade e atualiza os sliders correspondentes na interface.

<h3>SwitchLight</h3>

```csharp
        if (isOn)
        {
            lightIcon.SetActive(true);
            lightComponent.enabled = true;
            batteryUse = 0.35f;
        }
```
Liga a lanterna, habilitando a luz dela na câmera e sua imagem na interface, também colocando o gasto de bateria para o valor padrão.
```csharp
        else
        {
            lightIcon.SetActive(false);
            lightComponent.enabled = false;
            stunMode = false;
        }
```
Desliga a lanterna no menu e no componente e desliga o modo da luz UV.

<h3>SwitchStun</h3>

```csharp
if (stunMode)
{
    batteryUI.GetComponent<Image>().color = UVLight;
    lightIcon.GetComponent<Image>().color = UVLight;
    lightComponent.color = UVLight;
    batteryUse = 0.7f;

}
```
Coloca as cores da lanterna na UI e da luz na cena para o roxo UV e aumenta o consumo de bateria.

```csharp
else
        {
            batteryUI.GetComponent<Image>().color = Color.yellow;
            lightIcon.GetComponent<Image>().color = Color.yellow;
            lightComponent.color = Color.white;
        }
```
Quando o modo UV for desligado, volta para as cores padrão.

<h3>NoBattery</h3>

```csharp
        lightIcon.SetActive(false);
        isOn = false;
        stunMode = false;
        lightComponent.enabled = false;
        lightComponent.color = Color.white;
        lightIcon.GetComponent<Image>().color = Color.white;
```
Quando a lanterna ficar sem bateria, desativa a luz, desliga o modo UV e volta as cores para o padrão.

## Stunlight
Junto com o outro script, trava os inimigos pela lanterna
<h3>Atributos</h3>

```csharp
    private Rigidbody enemyHit;
    private NavMeshAgent enemyMove;

    [SerializeField] private Flashlight flashlight;
    [SerializeField] private PatrolEnemy enemyScript;
```
<ul>
  <li>enemyHit: rigidbody do inimigo para acessar seu objeto pela colisão</li>
  <li>flashlight: script que controla a lanterna</li>
  <li>enemyScript: script do inimigo acertado</li>
</ul>

<h3>OnTriggerStay</h3>

```csharp
    private void OnTriggerStay(Collider other)
    {
        enemyHit = other.GetComponent<Rigidbody>();
        enemyScript = other.GetComponent<PatrolEnemy>();

        if (enemyHit.gameObject.CompareTag("Enemy") && flashlight.stunMode && !enemyScript.getStunned)
        {

            enemyScript.canMove = false;
            enemyScript.getStunned = true;
            
        }
    }
```
Quando um colisor entra na trigger da lanterna, atribui seus componentes às variáveis e, se ele for um inimigo, a lanterna estiver no modo UV e ele não foi travado ainda, para seu movimento e trava ele.