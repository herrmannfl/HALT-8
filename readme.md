# HALT-8

Processador de 8 bits desenvolvido para fins acadêmicos utilizando a ferramenta Logisim-evolution (https://github.com/logisim-evolution/logisim-evolution).

## 📋 Conjunto de Instruções (ISA)

A arquitetura possui instruções de 12 bits, divididas em: **Opcode (3 bits)**, **Registrador - RFU (1 bit)** e **Dados/Endereço (8 bits)**.

| Mnemônico | Opcode | R | Dados / Endereço | Hex (Base) | Descrição |
| --- | --- | --- | --- | --- | --- |
| **NOP** | `000` | `0` | `00000000` | `0` | Nenhuma operação |
| **LOAD** | `001` | `0` | `00000000` | `2` | Carrega dado para o registrador |
| **STORE** | `010` | `0` | `00000000` | `4` | Salva o valor do registrador na memória |
| **ADD** | `011` | `0` | `00000000` | `6` | Soma valor ao registrador |
| **SUB** | `100` | `0` | `00000000` | `8` | Subtrai valor do registrador |
| **JMP** | `101` | `0` | `00000000` | `A` | Desvio incondicional de fluxo |
| **JZ** | `110` | `0` | `00000000` | `C` | Desvio se o resultado for zero |
| **HLT** | `111` | `0` | `00000000` | `E` | Interrompe a execução do clock |

---

## 🐛 Bugs Conhecidos

* **Falha no JMP:** A instrução `JMP` falha e não altera o fluxo do programa se for executada imediatamente após uma instrução `STORE`.
* **Instrução JZ:** Comportamento ainda não testado no circuito.

---

## ⚠️ Limitações / Não Implementados

* `LOAD`, `ADD` e `SUB` atualmente não realizam a leitura direta da memória RAM (operam apenas com valores imediatos).
* A instrução `HLT` ainda não possui lógica física implementada na Unidade de Controle para parar o clock.

---

## 🔍 Caso de Teste: Bug do JMP

O código abaixo demonstra a falha detectada. O desvio final para o endereço `0x0F` é ignorado pela CPU após a escrita na memória.

**Código de Máquina (Hexadecimal):**

```hex
2FD 602 803 40A A0F

```

**Assembly Equivalente:**

```assembly
LOAD  0xFD    ; Carrega o valor imediato 0xFD
ADD   0x02    ; Soma 2 ao registrador
SUB   0x03    ; Subtrai 3 do registrador
STORE 0x0A    ; Salva o resultado no endereço 0x0A
JMP   0x0F    ; [BUG] Este JMP falha logo após o STORE!

```
