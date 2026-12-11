# Term-metroTUPY
Projeto para avaliação com uso de pseudocódigo desenvolvido no Tupy Online.

## Versão 1.1.0

**O que mudou:** Foram adicionadas estruturas condicionais (se / senão se / senão) dentro das opções 1, 2, 3 e 4 do menu. O programa agora classifica a temperatura (usando a equivalência em Celsius ou Kelvin) e exibe uma frase correspondente:

- 40,0 °C ou mais (≥ 313,15 K): "Estou no deserto."
- 30,0 °C a 39,9 °C (≥ 303,15 K): "Estou na praia."
- 20,0 °C a 29,9 °C (≥ 293,15 K): "Tempo gostoso."
- 10,0 °C a 19,9 °C (≥ 283,15 K): "No sul faz frio."
- 0,0 °C a 9,9 °C (≥ 273,15 K): "Quero ver a neve."
- Abaixo de 0,0 °C (< 273,15 K): "Vou congelar."

**O que permaneceu igual:** O laço de repetição (máximo de 10 execuções), a declaração das variáveis, as fórmulas de conversão e a validação do selecionador.

## Versão 1.1.1

**O que mudou:**

1. **Declaração de variáveis movida para fora do loop**
   Antes (1.1.0): As variáveis `selecionador`, `temperatura` e `conversão` eram redeclaradas a cada repetição do `enquanto`.
   Agora (1.1.1): Todas são declaradas uma única vez antes do laço, evitando falhas de compilação e otimizando a memória.

2. **Validação de números negativos no menu**
   Antes (1.1.0): A condição `selecionador > 4` ignorava números negativos (como -1), reiniciando o menu sem aviso.
   Agora (1.1.1): Com `selecionador > 4 ou selecionador < 0`, qualquer opção fora de 0 a 4 exibe a mensagem de erro corretamente.

## Versão 1.1.2

**O que mudou:**

1. **Menu não trava mais com letras ou números decimais**
   Antes (1.1.1): Ao digitar uma letra (ex.: "a") ou um decimal (ex.: "1.5") no menu, o programa parava com "Erro na conversão para INTEIRO".
   Agora (1.1.2): A opção é lida como texto (`cadeia entrada`) e só é convertida para número se for "0", "1", "2", "3" ou "4". Qualquer outra entrada exibe "Digite um selecionador válido." sem travar.

2. **Mensagem correta na conversão Fahrenheit → Kelvin (opção 3)**
   Antes (1.1.1): As faixas eram comparadas pelo valor em Kelvin, que pode ter dízima (ex.: -40 °F virava 233.14999999999998 K) e cair na mensagem errada perto dos limites.
   Agora (1.1.2): As faixas da opção 3 são comparadas pela temperatura digitada em Fahrenheit (104, 86, 68, 50 e 32 °F), que são os mesmos limites e não têm dízima.

**O que permaneceu igual:** O laço de repetição, as quatro opções do menu, as fórmulas de conversão e as mensagens de sensação térmica.
