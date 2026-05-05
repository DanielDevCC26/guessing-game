# 🎯 Jogo da Adivinhação em Go

Este é um simples jogo de terminal desenvolvido em **Go (Golang)** onde o jogador precisa adivinhar um número sorteado entre **0 e 100**.

---

## 🚀 Como funciona

- O programa sorteia um número aleatório entre **0 e 100**
- O jogador tem **até 10 tentativas** para acertar
- A cada tentativa, o programa informa:
  - Se o número é **maior**
  - Ou **menor** que o chute informado
- Caso acerte:
  - Exibe uma mensagem de sucesso 🎉
  - Mostra quantas tentativas foram usadas
  - Lista os chutes feitos
- Caso erre todas:
  - Mostra o número correto
  - Exibe todas as tentativas realizadas

---

## 🧠 Conceitos utilizados

- Entrada de dados com `bufio.Scanner`
- Conversão de string para número com `strconv`
- Estruturas de controle (`for`, `switch`)
- Arrays em Go
- Tratamento de erros
- Uso de números aleatórios com `math/rand/v2`

---

## 📦 Como executar

1. Certifique-se de ter o Go instalado  
👉 https://go.dev/dl/

2. Clone o repositório ou copie o código

3. No terminal, navegue até a pasta do projeto

4. Execute o comando:

```bash
go run main.go