# 📊 Exercício — Matriz Quadrada (Diagonal e Negativos)

Programa que lê um número inteiro **N** e uma matriz quadrada de ordem **N** contendo números inteiros. O sistema exibe os elementos da diagonal principal e a quantidade total de valores negativos encontrados na matriz.

## 🧠 Conceitos Aplicados

Este exercício foca na manipulação de estruturas de dados bidimensionais e lógica de iteração eficiente:

* **Matrizes (Arrays Multidimensionais):** Declaração e inicialização de matrizes quadradas `int[N, N]` em C#.
* **Iteração Dupla:** Uso de laços `for` encadeados para percorrer linhas e colunas da estrutura.
* **Identificação de Diagonal Principal:** Aplicação da lógica onde os índices de linha e coluna são iguais (`A[i, i]`), otimizando o acesso sem a necessidade de percorrer toda a matriz.
* **Lógica Condicional:** Verificação de valores menores que zero para contagem de elementos negativos.

## 📥 Entrada

Uma linha contendo o número inteiro **N**, seguida por **N** linhas, cada uma contendo **N** números inteiros separados por espaço:

| Formato | Exemplo |
| :--- | :--- |
| N | 3 |
| Matriz (Linha x) | 5 -3 10 |

## 📤 Saída

A lista de elementos da diagonal principal e a contagem de negativos:

`DIAGONAL PRINCIPAL: <valores>`  
`QUANTIDADE DE NEGATIVOS = <valor>`

## 💡 Exemplos

| Entrada | Saída |
| :--- | :--- |
| 3 <br> 5 -3 10 <br> 15 8 2 <br> 7 9 -4 | **DIAGONAL PRINCIPAL: 5 8 -4** <br> **QUANTIDADE DE NEGATIVOS = 2** |

## 🛠️ Tecnologias

* **Linguagem:** C#
* **Plataforma:** .NET 8 / .NET 10
* **Versionamento:** Git

## ▶️ Como Executar

```bash
# Clone o repositório
git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)

# Acesse a pasta do exercício
cd MatrizExercicio

# Execute o projeto
dotnet run
