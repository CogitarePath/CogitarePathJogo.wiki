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

```csharp
 Cursor.lockState = CursorLockMode.Locked;
 IsRunning = false;
 UIcleanerScript.ControlAnimations(animator, true, "Normal_Idle");
 MaxStamina = 100;
 Stamina.maxValue = MaxStamina;
 ActualStamina = MaxStamina;
 Stamina.value = ActualStamina; 
```


# Update
```csharp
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
```
#