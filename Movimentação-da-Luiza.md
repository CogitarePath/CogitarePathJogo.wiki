# Setup
 Para o funcionamento pleno da movimentação da Luiza, são necessários os atributos, colocados no inspetor: barra de estamina, sanidade, câmera do jogador (que é uma FreeLock Cam), character controller, animator e os valores numéricos para velocidade e gravidade. Alguns outros atributos não afetam o funcionamento da movimentação, mas os listados aqui, possivelmente ocasionarão em problemas se não estarem setados por conta de verificações.

# PlayerMov
 O funcionamento da movimentação do jogador é simples, através de alguns cálculos determinados a frente do jogador (o qual é feito usando de base os valores de inputs horizontais e verticais do jogaddor), aplicando um ```transform.forward```. Ou seja, a posição do jogador será alterada para que o mesmo se mova para frente e para que não houvesse quaisquer problema envolvendo a rotação do jogador, já que de certa forma, pelo movimento ser feito com o ```forward```, utilizamos de um objeto vazio que altera a rotação do jogador, esse mesmo objeto serve como referência para o ```FreeLockCaM```.
 O movimento consiste basicamente nisso, sendo também aplicada uma força para manter o jogador no chão (através do VerticalVelocity, que antes era multiplicada pela gravidade, mas foi retirado para alguns testes). Essa força pega o character controller do personagem e usa o Move do mesmo para faze-lo cair se estiver em uma altura mais alta, conforme o resultado de uma verificação.
 Abaixo, estarão os trechos de código com uma explicação breve de suas funcionalidades dentro do script:

# Start
```csharp
  GameObject UICleanerRef = GameObject.FindGameObjectWithTag("UICleaner");
 if(UICleanerRef != null)
{
    UIcleanerScript = UICleanerRef.GetComponent<UICleaner>();
}
characterController = GetComponent<CharacterController>();
if (animator == null)
{
    animator = GetComponent<Animator>();
}
```
 - Essa parte do start serve para pegar algumas referências que são utilizadas para funcionalidades e as animações da Luiza. O UICleaner possui um método para administrar as animações e além disso, um para limpar objetos, sendo útil para diferentes scripts do jogo. Se o tal componente não existir, no caso do Animator, ele pegará o componente de animação do jogador. Agora, para o UICleaner, se o objeto com uma tag específica ("UICleaner") existir, ele pegará o componente desse objeto e fará a variável UICleanerScript referenciar ao script dentro do objeto. O charactercontroller é pego direto sem verificação, porém, o mesmo se encontra dentro do objeto do player, dificultando possíveis erros.

```csharp
 Cursor.lockState = CursorLockMode.Locked;
 IsRunning = false;
 UIcleanerScript.ControlAnimations(animator, true, "Normal_Idle");
 MaxStamina = 100;
 Stamina.maxValue = MaxStamina;
 ActualStamina = MaxStamina;
 Stamina.value = ActualStamina; 
```
- Essa parte do código serve para que possamos configurar os estados iniciais da Luiza, aplicando: o mouse fixado na tela, a corrida como falsa, a animação de idle como verdadeira, a estamina máxima como 100, qual será o valor inicial da estamina (igual ao valor maximo), e algumas referências para que a diminuição de esstamina ocorra e a barra de estamina (a qual é um slider), rode perfeitamente.

# Update
```csharp
  Stamina.value = ActualStamina;
  if (freeze) return;
  GroundVerify();
  MyInput();
  MovePlayer();
  if (!IsRunning && ActualStamina < MaxStamina && !isResting)
  {
      StartCoroutine(Resting(1f));
  }
  if (IsRunning)
  {
      FlashlightScript.isOn = false;
  }
  }
```
 - Atualiza constantemente o valur da barra de estamina com o valor da estamina atual (variável). Também verifica se o jogador está congelado (freeze), se estiver, suspende o código a partir da mesma linha, senão, roda os 3 métodos: GroundVerify(), MyInput() e MovePlayer.
 Além disso, também faz duas verificações: se não estiver correndo e a estamina estiver abaixo do máximo e também já não estiver em estado de "Descanso", inicia a coroutina de recuperação de estamina: Resting(1f), passando um valor float que será o valor de recuperação. O segundo verifica se o jogador está correndo para impedir do jogador de ativar a lanterna enquanto corre e outros bugs visuais.

# MyInput
```csharp
    private void MyInput()
    {
        horizontalInput = UnityEngine.Input.GetAxisRaw("Horizontal");
        verticalInput = UnityEngine.Input.GetAxisRaw("Vertical");
    }```
- O MyInput serve para que possamos pegar os inputs do jogador e utiliza-los para aplicar uma movimentação mais personalizada e dinâmica dentro do PlayerMove.

# GroundVerify
```csharp
  private void GroundVerify()
  {
      Vector3 rayOrigin = characterController.bounds.center;
      float rayLength = (characterController.height / 2f) + 0.1f;
      IsGrounded = Physics.Raycast(rayOrigin, Vector3.down, rayLength, WhatIsGround);
  }```
- Esse método é chamado no Update para haja uma constante verificação do estado do "IsGrounded". Essa verificação é feita através do lançamento de um RayCast originado do centro do CharacterController do Player, determinando a largura do raio com base no tamanho do jogador. Se o raio bater em um objeto com a layer "IsGrounded", essa variável será verdadeira, senão, será falsa.

# PlayerMove

```csharp
   moveDirection = orientation.forward * verticalInput + orientation.right * horizontalInput;
   moveDirection.y = 0;
   Vector3 move = moveDirection.normalized * moveSpeed;

   if (IsGrounded) // Se estiver no chão, aplicará uma leve força vertical para mante-lo nele
   {
       if (verticalVelocity < 0)
           verticalVelocity = -2f; // fixa o player ao chão sem tremer
   }
   else
   {
       verticalVelocity += -90;
   }
   // Aplicação da gravidade, no caso, aplica uma força vertical que antes era potencializada com o GravityStrength, mas foi mudado para testes

   Vector3 finalMove = move;
   finalMove.y = verticalVelocity;
   // Aplica o movimento no eixo Y, no caso, faz a personagem ir até o chão

   characterController.Move(finalMove * Time.deltaTime);

   Vector3 lookDirection = orientation.forward;
   lookDirection.y = 0f;
   lookDirection.Normalize();

   characterController.Move((move + new Vector3(0, 0)) * Time.deltaTime);
   if (lookDirection != Vector3.zero)
   {
       transform.forward = lookDirection;
   }
```
 - Essa parte do MovePlayer serve especificamente para aplicar a movimentação para frente do jogador e a gravidade. Funciona da seguinte forma: Pegamos a frente do jogador utilizando os inputs e outros parâmetros, atribuindo ao Vector3 moveDirection (que possuírá um Y = 0 para evitar que o jogador possa voar para cima e outros problemas). Assim, criamos uma variável local chamada move que conforme avançarmos no código, definirá a movimentação final.
 A movimentação é aplicada diretamente no CharacterController do jogador e posteriormente, a gravidade também é aplicada. Sobre a gravidade, ela só é aplicada ao jogador caso ele não esteja "No Chão", estado o qual é verificado através de um RayCast de outro método. Caso não esteja, aplica uma verticalVelocity de -90 (vai diminuindo até o jogador chegar ao chão) e atribue isso dentro do CharacterController.Move().
 Por fim, se o lookDirection for diferente de 0, aplica o forward em direção ao lookDirection.

```csharp
   if (horizontalInput != 0 || verticalInput != 0) // Verifica se está tendo inputs
   {
       UIcleanerScript.CleanInterface(PlayerCam, FreeLockCams, true, false);
       UIcleanerScript.ControlAnimations(animator, false, "Run", "Normal_Idle", "IdleLantern", "Crouch");
       IsRunning = false;

       if (!FlashlightScript.isOn)
       {
           FlashlightScript.CantUse = true;
           UIcleanerScript.ControlAnimations(animator, false, "WalkWithFlash");
           UIcleanerScript.ControlAnimations(animator, true, "Walk");
       }
       else
       {
           FlashlightScript.CantUse = false;
           UIcleanerScript.ControlAnimations(animator, false, "Walk");
           UIcleanerScript.ControlAnimations(animator, true, "WalkWithFlash");
       }
```
 - Esse outro trecho do PlayerMove serve para a aplicação de animações com base em algumas verificações: Primeiro, ele seta as animações como falso para que não haja nenhum problema de duas animações rodarem simutanêamente. Após isso, faz duas verificações: verifica se a lanterna está desligada, para assim, tocar a animação de andar normal e seta a variável booleana "CantUse" como verdadeira (essa fará com que o jogador não possa ligar a lanterna enquanto estiver andando), senão, toca a animação de andar com a lanterna e seta o "CantUse" como falso. 
 O método ControlAnimations vem também do UICleaner, permitindo a ativação ou desativação de diferentes animações de uma vez. 

```csharp
          moveSpeed = 2 + MoveSpeedVar;

        StopCoroutine(WaitTimeRoutine);
        SwitchtoFreeLock = false;

        if (UnityEngine.Input.GetKey(KeyCode.LeftShift) && ActualStamina > 0)
        {
            FlashlightScript.CantUse = true;
            IsRunning = true;
            UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "Crouch");
            UIcleanerScript.ControlAnimations(animator, true, "Run");

            SoundManagerScript.PlayAudio(SoundManagerScript.SoundEffectSource, PlayerEffects[1]);
            moveSpeed = RunningSpeed + MoveSpeedVar;
            ActualStamina -= Time.deltaTime * 10;

        }

        // Se o jogador apertar o shift e a estamina for maior que 0, toca a animação de corrida, aumenta a velocidade e diminui de forma dinâmica estamina
        
        if (UnityEngine.Input.GetKey(KeyCode.V))
        {
            IsRunning = false;
            isCrouching = !isCrouching;
            UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "Run", "Normal_Idle");
            UIcleanerScript.ControlAnimations(animator, true, "Crouch");
            moveSpeed = MoveSpeedVar / 2;
            ActualStamina -= Time.deltaTime * 1;
            PatrolEnemy.shadowEnemyRange = PatrolEnemy.shadowEnemyRange / 2;
            // Fazer diminuir o alcance dos inimigos Sombra de Bruxa
        }
            SoundManagerScript.PlayAudio(SoundManagerScript.SoundEffectSource, PlayerEffects[0]);
    }
    else
    {
        SoundManagerScript.StopAudio(SoundManagerScript.SoundEffectSource);
        FlashlightScript.CantUse = false;
        IsRunning = false;

        if (!FlashlightScript.isOn)
        {
            Debug.Log("Estado da animação: Idle normal");
            UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "IdleLantern", "Run", "Crouch");
            UIcleanerScript.ControlAnimations(animator, true, "Normal_Idle");
        }
        else if (FlashlightScript.isOn)
        {
            UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "Run", "Crouch", "Normal_Idle");
            UIcleanerScript.ControlAnimations(animator, true, "IdleLantern");

            Debug.Log("Estado da animação: Idle lanterna");
        }
        if (!SwitchtoFreeLock)
        {
            WaitTimeRoutine = StartCoroutine(WaitTime());
        }
        // Se não ter trocado as câmeras para o modo livre, inicia a coroutina para contar o tempo
    }
}
```
 - Esse trecho do cóigo segue uma lógica parecida com a anterior, fazendo algumas verificações e atribuindo alguns valores. Inicialmente, seta a velocidade de andar normal, a qual é calculada da seguinte forma: ```moveSpeed = 2 + MoveSpeedVar;```, com o MoveSpeedVar sendo uma variável criada com o intuito de ser alterada no inspetor para melhor se encaixar ao determinado cenário. 
 Após isso, fazemos uma verificação de input, se o jogador apertar o shift (```if (UnityEngine.Input.GetKey(KeyCode.LeftShift) && ActualStamina > 0)```) e a estamina for maior que 0, rodará a corrida da Luiza: O "CantUse" e o "IsRunning" são atribuidos como verdadeiros, as animações são manipuladas para que só toque a de corrida e nesse trecho da corrida, é chamaddo um método da classe SoundManager, o PlayAudio(), para tocar um efeito sonoro de corrida. Por fim, a estamina começa a ser diminuída de forma constante.
  Abaixo, possuimos mais uma verificação de input:  ```if (UnityEngine.Input.GetKey(KeyCode.C))```, o qual se for verdadeiro: atribui o "IsRunning" como falso e o "IsCrouching" como true, seta somente a animação "Crouch" dcomo verdadeira, diminue a velocidade do jogador através do seguinte cálculo: ```moveSpeed = MoveSpeedVar / 2;```, diminue a estamina aos poucos (simulando o esforço de tá andando agachada) e diminue o alcance dos Sombras de Bruxa através da seguinte linha:  ``` PatrolEnemy.shadowEnemyRange = PatrolEnemy.shadowEnemyRange / 2;  ```. Ou seja, enquanto a tecla C estiver sendo clicada, o jogador estará agachado e os inimigos terão um alcance de detecção menor.
 Se nenhuma das teclas estiverem sendo pressionadas, toca um áudio (através do PlayAudio) da Luiza andando, já que caso o jogador não esteja correnddo ou agachado, ele estará andando, isso se os valores de input forem diferentes de 0.
  E caso o jogador não esteja se movendo, ou seja, os inputs estejam zerados, fará um processo para que as animações, àudios e outros booleanos sejam desativados, conforme a ordem a seguir: primeiro desaiva o àudio que estaria tocando na AudioSource "SoundEffectSource", um atributo da classe SoundManager, seta "CantUse" e "IsRunning" como falsos e logo após faz 3 verificações: se a lanterna estiver ligada e o jogador não estiver movendo, toca a animação de Idle com a lanterna (uma animação dela parada se mexendo) e se não estiver ligada, troca a animação de Idle normal (é na seguinte ordem: verifica se está desligada, senão, verifica se está ligada e toca as respectivas animações). Por fim, se o "SwitchtoFreeLock", o qual é o boolean que identifica se vai ter a troca para a câmera secundária, for falso e o jogador estiver parado, irá iniciar a coroutina WaitTime().
```csharp
   private IEnumerator WaitTime()
   {
       SwitchtoFreeLock = true;
       yield return new WaitForSeconds(60);
       Debug.Log("Estado da Coroutine WaitTime: Rodando!");
       UIcleanerScript.CleanInterface(PlayerCam, FreeLockCams, false, true);
   }
   // Espera 60 segundos que o jogador esteja AFK para trocar para as câmeras livres
```
 - Esse método serve para aplicar uma mecânica de "AFK", ou seja, quando o jogador estiver parado por muito tempo, sua câmera será trocada para outra com liberddade na sua rotação. Primeiro atribuirmos o boolean "SwitchtoFreeLock" como verdadeiro, logo depois aplicando um WaitForSeconds para criar o tempo que o jogo esperará por algum input para determinar se irá setar a câmera secundária e por fim, utiliza de um método do UICleaner (o qual remove e ativa objetos), para desativar a PlayerCam e ativar a FreelockCam (a qual é a secundária).

```csharp
 private IEnumerator Resting(float DelayTime)
 {
     isResting = true;

     // Espera o tempo configurado
     yield return new WaitForSeconds(DelayTime);

     // Recupera a stamina gradualmente
     while (!IsRunning && ActualStamina < MaxStamina)
     {
         ActualStamina += Time.deltaTime * 15f; // taxa de recuperação
         if (ActualStamina > MaxStamina)
             ActualStamina = MaxStamina;

         Stamina.value = ActualStamina;
         yield return null; // espera 1 frame
     }

     isResting = false;
 }
```
 - Uma coroutina para restaurar a estamina do jogador aos poucos, de forma dinâmica. Primeiro aplica o IsResting como verdadeiro, para que não sejam iniciadas inúmeras coroutinas ao mesmo tempo (conforme está na verificação do Update) e depois aplica um WaitForSeconds para que o código abaixo não seja rodado instantaneamente e várias vezes. Assim, inicia um loop que irá se manter enquanto o jogador não estiver correndo e a estamina for abaixo do máximo. Aplica um aumento contínuo e leve na estamina atual usando o Time.deltaTime * 15f e se mantém verificando se a estamina atual é maior que o máximo, para assim, deixa-la sem nenhum possível aumento (não ultrapassar o valor limite de 100). No final, faz o boolean "IsResting" voltar a ser falso, caso o jogador já tenha recuperado totalmente sua estamina.
```csharp
    // Método para resetar posição do jogador ao morrer
    public void DeathReset()
    {
        characterController.enabled = false; // Desativa CharacterController para reposicionar
        transform.position = spawn.position;  // Move para ponto de spawn
        characterController.enabled = true;   // Reativa CharacterController
    }
}
```
 - Método para resetar a posição do jogador para uma posição específica (utiliza o transform de um objeto vazio para determinar onde o jogador irá ser gerado).

# Código Completo: 

```csharp
using UnityEngine;
using UnityEngine.UI;
using System.Collections;
using Unity.Cinemachine;
using Unity.VisualScripting;

public class PlayerMove : MonoBehaviour
{
    public CharacterController characterController;


    public SoundManager SoundManagerScript;
    public UICleaner UIcleanerScript;

    public Flashlight FlashlightScript;
    public Animator animator;
    public Slider Stamina;

    private bool isResting;
    private bool isCrouching;
    private bool IsRunning;
    private bool SwitchtoFreeLock;

    public bool IsGrounded;
    public bool freeze;

    private float horizontalInput;
    private float verticalInput;

    private float MaxStamina, ActualStamina;
    public float moveSpeed, MoveSpeedVar, RunningSpeed;
    public float playerHeight = 2f;


    public float verticalVelocity = 0f;
    public float gravityStrength = -20f;
    private Vector3 moveDirection;

    private Coroutine WaitTimeRoutine;

    public GameObject PlayerCam;
    public GameObject[] FreeLockCams;

    public Transform spawn;
    public Transform orientation;

    public AudioClip[] PlayerEffects;

    public LayerMask WhatIsGround;
    

    void Awake()
    {
        transform.position = SaveControl.playerPosition;
    }

    void Start()
    {
        GameObject UICleanerRef = GameObject.FindGameObjectWithTag("UICleaner");
         if(UICleanerRef != null)
        {
            UIcleanerScript = UICleanerRef.GetComponent<UICleaner>();
        }
        characterController = GetComponent<CharacterController>();
        if (animator == null)
        {
            animator = GetComponent<Animator>();
        }
        // Pegando alguns componentes

        Cursor.lockState = CursorLockMode.Locked;

        IsRunning = false;
        UIcleanerScript.ControlAnimations(animator, true, "Normal_Idle");
        MaxStamina = 100;
        Stamina.maxValue = MaxStamina;
        ActualStamina = MaxStamina;
        Stamina.value = ActualStamina; 
        // Setando os atributos iniciais da Luiza

    }

    void Update()
    {
        Stamina.value = ActualStamina;
        if (freeze) return;
        GroundVerify();
        MyInput();
        MovePlayer();

        // Corrigido: inicia a corrotina apenas uma vez
        if (!IsRunning && ActualStamina < MaxStamina && !isResting)
        {
            StartCoroutine(Resting(1f));
        }
        if (IsRunning)
        {
            FlashlightScript.isOn = false;
        }
        }

    private void MyInput()
    {
        horizontalInput = UnityEngine.Input.GetAxisRaw("Horizontal");
        verticalInput = UnityEngine.Input.GetAxisRaw("Vertical");
    }

    private void GroundVerify()
    {
        Vector3 rayOrigin = characterController.bounds.center;
        float rayLength = (characterController.height / 2f) + 0.1f;
        IsGrounded = Physics.Raycast(rayOrigin, Vector3.down, rayLength, WhatIsGround);
    }

    private void MovePlayer()
    {
        moveDirection = orientation.forward * verticalInput + orientation.right * horizontalInput;
        moveDirection.y = 0;
        Vector3 move = moveDirection.normalized * moveSpeed;

        if (IsGrounded) // Se estiver no chão, aplicará uma leve força vertical para mante-lo nele
        {
            if (verticalVelocity < 0)
                verticalVelocity = -2f; // fixa o player ao chão sem tremer
        }
        else
        {
            verticalVelocity += -90;
        }
        // Aplicação da gravidade, no caso, aplica uma força vertical que antes era potencializada com o GravityStrength, mas foi mudado para testes

        Vector3 finalMove = move;
        finalMove.y = verticalVelocity;
        // Aplica o movimento no eixo Y, no caso, faz a personagem ir até o chão

        characterController.Move(finalMove * Time.deltaTime);

        Vector3 lookDirection = orientation.forward;
        lookDirection.y = 0f;
        lookDirection.Normalize();

        characterController.Move((move + new Vector3(0, 0)) * Time.deltaTime);
        if (lookDirection != Vector3.zero)
        {
            transform.forward = lookDirection;
        }

        if (horizontalInput != 0 || verticalInput != 0) // Verifica se está tendo inputs
        {
            UIcleanerScript.CleanInterface(PlayerCam, FreeLockCams, true, false);
            UIcleanerScript.ControlAnimations(animator, false, "Run", "Normal_Idle", "IdleLantern", "Crouch");
            IsRunning = false;

            if (!FlashlightScript.isOn)
            {
                FlashlightScript.CantUse = true;
                UIcleanerScript.ControlAnimations(animator, false, "WalkWithFlash");
                UIcleanerScript.ControlAnimations(animator, true, "Walk");
            }
            else
            {
                FlashlightScript.CantUse = false;
                UIcleanerScript.ControlAnimations(animator, false, "Walk");
                UIcleanerScript.ControlAnimations(animator, true, "WalkWithFlash");
            }
            // Se a lanterna estiver desligada, roda o Walk normal, senão, roda o Walk com a lanterna

                moveSpeed = 2 + MoveSpeedVar;

            StopCoroutine(WaitTimeRoutine);
            SwitchtoFreeLock = false;

            if (UnityEngine.Input.GetKey(KeyCode.LeftShift) && ActualStamina > 0)
            {
                FlashlightScript.CantUse = true;
                IsRunning = true;
                UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "Crouch");
                UIcleanerScript.ControlAnimations(animator, true, "Run");

                SoundManagerScript.PlayAudio(SoundManagerScript.SoundEffectSource, PlayerEffects[1]);
                moveSpeed = RunningSpeed + MoveSpeedVar;
                ActualStamina -= Time.deltaTime * 10;

            }

            // Se o jogador apertar o shift e a estamina for maior que 0, toca a animação de corrida, aumenta a velocidade e diminui de forma dinâmica estamina
            
            if (UnityEngine.Input.GetKey(KeyCode.V))
            {
                IsRunning = false;
                isCrouching = !isCrouching;
                UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "Run", "Normal_Idle");
                UIcleanerScript.ControlAnimations(animator, true, "Crouch");
                moveSpeed = MoveSpeedVar / 2;
                ActualStamina -= Time.deltaTime * 1;
                PatrolEnemy.shadowEnemyRange = PatrolEnemy.shadowEnemyRange / 2;
                // Fazer diminuir o alcance dos inimigos Sombra de Bruxa
            }
                SoundManagerScript.PlayAudio(SoundManagerScript.SoundEffectSource, PlayerEffects[0]);
        }
        else
        {
            SoundManagerScript.StopAudio(SoundManagerScript.SoundEffectSource);
            FlashlightScript.CantUse = false;
            IsRunning = false;

            if (!FlashlightScript.isOn)
            {
                Debug.Log("Estado da animação: Idle normal");
                UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "IdleLantern", "Run", "Crouch");
                UIcleanerScript.ControlAnimations(animator, true, "Normal_Idle");
            }
            else if (FlashlightScript.isOn)
            {
                UIcleanerScript.ControlAnimations(animator, false, "Walk", "WalkWithFlash", "Run", "Crouch", "Normal_Idle");
                UIcleanerScript.ControlAnimations(animator, true, "IdleLantern");

                Debug.Log("Estado da animação: Idle lanterna");
            }
            if (!SwitchtoFreeLock)
            {
                WaitTimeRoutine = StartCoroutine(WaitTime());
            }
            // Se não ter trocado as câmeras para o modo livre, inicia a coroutina para contar o tempo
        }
    }

    private IEnumerator WaitTime()
    {
        SwitchtoFreeLock = true;
        yield return new WaitForSeconds(60);
        Debug.Log("Estado da Coroutine WaitTime: Rodando!");
        UIcleanerScript.CleanInterface(PlayerCam, FreeLockCams, false, true);
    }
    // Espera 60 segundos que o jogador esteja AFK para trocar para as câmeras livres
    private IEnumerator Resting(float DelayTime)
    {
        isResting = true;

        // Espera o tempo configurado
        yield return new WaitForSeconds(DelayTime);

        // Recupera a stamina gradualmente
        while (!IsRunning && ActualStamina < MaxStamina)
        {
            ActualStamina += Time.deltaTime * 15f; // taxa de recuperação
            if (ActualStamina > MaxStamina)
                ActualStamina = MaxStamina;

            Stamina.value = ActualStamina;
            yield return null; // espera 1 frame
        }

        isResting = false;
    }

    // Método para resetar posição do jogador ao morrer
    public void DeathReset()
    {
        characterController.enabled = false; // Desativa CharacterController para reposicionar
        transform.position = spawn.position;  // Move para ponto de spawn
        characterController.enabled = true;   // Reativa CharacterController
    }
}
```