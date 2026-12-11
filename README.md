# Term-metroTUPY
Projeto para avaliação com uso de pseudocódigo desenvolvido no Tupy Online.

# Conversor de Temperaturas — Histórico de Versões

Este documento registra a evolução do pseudocódigo do conversor de temperaturas, seguindo o padrão de [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## Resumo das Versões

| Versão | Tipo | Resumo das Alterações |
| --- | --- | --- |
| `1.0.0` | `Major` | Versão inicial com conversões básicas de temperatura. |
| `1.1.0` | `Minor` | Adição de mensagens descritivas de sensação térmica após as conversões. |
| `1.1.1` | `Patch` | Ajuste de escopo de variáveis e validação de opções negativas no menu. |
| `1.1.2` | `Patch` | Blindagem contra entrada de texto no menu e correção de precisão em Kelvin. |
| `1.1.3` | `Patch` | Refatoração e simplificação da lógica de seleção do menu. |

## Detalhamento por Versão

### [1.0.0] — Lançamento Inicial (Major)

- Menu interativo em laço `enquanto` limitado a até 10 execuções (`contador < 10`).
- Opção de encerramento antecipado (`0`).
- Quatro operações de conversão térmica:
  1. `Celsius → Fahrenheit`
  2. `Fahrenheit → Celsius`
  3. `Fahrenheit → Kelvin`
  4. `Celsius → Kelvin`
- Tratamento básico de erro para opções maiores que `4`.

### [1.1.0] — Adição de Feedback Climático (Minor)

- **Sensação térmica:** Inclusão de estruturas condicionais (`se / senão se / senão`) após cada cálculo de conversão para classificar a temperatura e exibir uma mensagem correspondente:

| Celsius | Kelvin | Mensagem exibida |
| --- | --- | --- |
| ≥ 40,0 °C | ≥ 313,15 K | `"Estou no deserto."` |
| ≥ 30,0 °C | ≥ 303,15 K | `"Estou na praia."` |
| ≥ 20,0 °C | ≥ 293,15 K | `"Tempo gostoso."` |
| ≥ 10,0 °C | ≥ 283,15 K | `"No sul faz frio."` |
| ≥ 0,0 °C | ≥ 273,15 K | `"Quero ver a neve."` |
| < 0,0 °C | < 273,15 K | `"Vou congelar."` |

### [1.1.1] — Escopo de Variáveis e Validação Negativa (Patch)

- **Escopo de variáveis:** As declarações de `selecionador`, `temperatura` e `conversão` foram movidas de dentro do laço `enquanto` para o início do algoritmo, evitando redeclarações a cada iteração.
- **Validação do menu:** A condição de erro foi atualizada de `selecionador > 4` para `selecionador > 4 ou selecionador < 0`, alertando o usuário também quando números negativos são informados.

### [1.1.2] — Blindagem de Entrada e Precisão em Kelvin (Patch)

- **Prevenção de erro de tipo (`Type Mismatch`):** Introdução da variável `cadeia entrada` para ler a opção do menu como texto antes de validar e converter com `inteiro(entrada)`. Entradas fora do intervalo `"0"` a `"4"` (incluindo letras e símbolos) passaram a disparar o aviso de erro sem interromper a execução.
- **Precisão na escala Kelvin (Opção 3):** As faixas de sensação térmica passaram a comparar diretamente a entrada original em Fahrenheit (`>= 104.0`, `86.0`, `68.0`, `50.0`, `32.0`) em vez do valor convertido em Kelvin (`>= 313.15`), evitando falhas causadas por imprecisão de ponto flutuante.

### [1.1.3] — Refatoração e Simplificação do Menu (Patch)

- **Remoção de variáveis auxiliares:** Eliminação da variável `selecionador` e da função de conversão `inteiro()`. O código passou a comparar a variável `cadeia entrada` diretamente nas estruturas condicionais (`"0"` a `"4"`).
- **Validação antecipada:** A verificação de erro foi movida para logo após o `ler(entrada)` utilizando o operador lógico `e`, exibindo `"Digite uma entrada válida"` imediatamente antes de avaliar as opções e eliminando o bloco `senão se` final.
- **Formatação:** Correção na indentação da instrução `escrever("Vou congelar.")` dentro da opção `"4"`.
