# Aula 02: Estruturas de Seleção, Desvios Condicionais e Repetição

## Seleção Simples e Dupla

Na aula anterior, estudamos algoritmos puramente sequenciais (onde toda instrução é executada sem exceção). Contudo, problemas do mundo real exigem que determinadas instruções sejam executadas **apenas se uma condição for verdadeira**, ou que caminhos alternativos sejam tomados.

### 1. Seleção Simples (`se-então`)

Executa uma instrução (ou bloco) somente se a expressão lógica for avaliada como **verdadeira**; caso seja falsa, nada é feito.

* Sintaxe em Pseudolinguagem:

```pascal
se <expressão lógica>
então <comando>

```

### 2. O Papel do Comando Composto (`início ... fim`)

Quando mais de uma ação precisa ser executada dentro do `então` ou do `senão`, agrupam-se as instruções delimitando-as com `início` e `fim`, formando sintaticamente um único comando composto.

```pascal
algoritmo "Selecao_Simples"
var
   nota1, nota2, nota3, media: real
inicio
   escreva("Digite a nota 1: ")
   leia(nota1)
   escreva("Digite a nota 2: ")
   leia(nota2)
   escreva("Digite a nota 3: ")
   leia(nota3)

   se (nota1 >= 6) e (nota2 >= 6) e (nota3 >= 6) entao
      media <- (nota1 + nota2 + nota3) / 3
      escreval("Media: ", media:4:2)
   fimse
fimalgoritmo

```

### 3. Seleção Dupla (`se-então-senão`)

Garante a execução de **um de dois caminhos mutuamente exclusivos** a partir de um único teste booleano.

```pascal
algoritmo "Selecao_Dupla"
var
   media: real
inicio
   escreva("Digite a media do aluno: ")
   leia(media)

   se media >= 6.0 entao
      escreval("Aprovado")
   senao
      escreval("Reprovado")
   fimse
fimalgoritmo
```

* **Simbologia ANSI em Fluxograma:** O bloco de decisão é representado por um **losango**, que possui obrigatoriamente uma linha de entrada e **duas linhas de saída identificadas** (`verdadeiro` e `falso`).

---

## Seleção Aninhada e Seleção Múltipla

### 1. Comandos Aninhados (Encadeados)

Permitem avaliar regras hierárquicas sucessivas. Uma vez encontrada uma condição verdadeira, os ramos subsequentes contidos na cláusula `senão` não são avaliados, economizando processamento computacional em relação a múltiplos `se` independentes.

```pascal
algoritmo "Selecao_Aninhada"
var
   media: real
   conceito: caractere
inicio
   escreva("Digite a media do aluno: ")
   leia(media)

   se media >= 9.0 entao
      conceito <- "A"
   senao
      se media >= 7.5 entao
         conceito <- "B"
      senao
         se media >= 6.0 entao
            conceito <- "C"
         senao
            conceito <- "D"
         fimse
      fimse
   fimse

   escreval("Conceito: ", conceito)
fimalgoritmo
```

### 2. Comando de Seleção Múltipla (`caso ... seja`)

Substitui cadeias longas de `se-senão-se` quando a decisão se baseia no valor ordinal exato (como `inteiro` ou `caractere`) de uma única expressão.

* Sintaxe:

```pascal
caso <expressão> seja
    <rótulo 1>: <comando 1>
    <rótulo 2>: <comando 2>
    [senão <comandos>]
fim caso

```

---

## Transações com Desconto e Validação

### Estudo de Caso: Classificação de Transações e Processamento em Lote

Em pipelines de ingestão para Big Data e e-commerce, precisamos validar a integridade dos dados de entrada, calcular regras de faturamento com base no tipo de registro e repetir o processo até o término do lote de dados.

* **Regras de Negócio:**
1. A transação recebe um código de livro: `'A'` (R$ 10,00), `'B'` (R$ 20,00) ou `'C'` (R$ 30,00).

2. Recebe a quantidade vendida de livros.

3. Se a quantidade for superior a 10 unidades, emite aviso de venda em escala.

4. O algoritmo processa transações continuamente até que seja digitado um código de parada `'F'` (sentinela / marca de parada após os dados).

### Implementação do Algoritmo em Pseudocódigo Estruturado

```pascal
algoritmo "FaturamentoTransacoes"
// PROCESSA VENDAS DE LIVROS ATE O CODIGO DE TERMINO "F"
var
   codigo: caractere
   quantidade: inteiro
   valorPagar: real
inicio
   escreva("Digite o codigo do livro (A, B, C ou F para sair): ")
   leia(codigo)

   enquanto codigo <> "F" faca
      escreva("Digite a quantidade vendida: ")
      leia(quantidade)

      escolha codigo
         caso "A"
            valorPagar <- quantidade * 10
         caso "B"
            valorPagar <- quantidade * 20
         caso "C"
            valorPagar <- quantidade * 30
         outrocaso
            valorPagar <- 0
            escreval("Codigo de item invalido!")
      fimescolha

      se valorPagar > 0 entao
         escreval("Valor a pagar: R$ ", valorPagar:4:2)
         se quantidade > 10 entao
            escreval("Aviso: Lote com mais de 10 unidades vendidas.")
         fimse
      fimse

      escreval("")
      escreva("Digite o proximo codigo (A, B, C ou F para sair): ")
      leia(codigo) // Leitura do proximo registro ou sentinela de parada
   fimenquanto
fimalgoritmo

```

#### Fluxo Lógico em Diagrama (Mermaid / Padrão draw.io)

```mermaid
flowchart TD
    A([Início]) --> B[/Ler codigo/]
    B --> C{codigo != 'F'?}
    C -- Falso --> Z([Fim])
    C -- Verdadeiro --> D[/Ler quantidade/]
    D --> E{codigo?}
    E -- 'A' --> F1[valorPagar = quantidade * 10]
    E -- 'B' --> F2[valorPagar = quantidade * 20]
    E -- 'C' --> F3[valorPagar = quantidade * 30]
    E -- Outro --> F4[/Exibir 'Código inválido'/]
    F1 --> G{valorPagar > 0?}
    F2 --> G
    F3 --> G
    F4 --> G
    G -- Verdadeiro --> H[/Exibir valorPagar/]
    H --> I{quantidade > 10?}
    I -- Verdadeiro --> J[/Exibir Aviso: > 10 un/]
    I -- Falso --> K[/Ler codigo/]
    J --> K
    G -- Falso --> K
    K --> C

```

## Validação com Teste de Mesa e Encerramento

Para validar algoritmos com bifurcações condicionais, o **teste de mesa** deve necessariamente abranger casos que ativem os ramos `verdadeiro` e `falso`, bem como rótulos inválidos.

#### Rastreamento da Simulação (Simulação de 3 Registros)

| Passo | Linha Executada | `codigo` | `quantidade` | `valorPagar` | Condição Avaliada | Saída Gerada em Tela |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | `início` | - | - | - | - | - |
| **2** | `ler (codigo)` | `'B'` | - | - | - | - |
| **3** | `enquanto ...` | `'B'` | - | - | `'B' <> 'F'` (V) | - |
| **4** | `ler (quantidade)` | `'B'` | 12 | - | - | - |
| **5** | `caso codigo seja` | `'B'` | 12 | **240.0** | Rótulo `'B'` acionado | - |
| **6** | `se valorPagar > 0` | `'B'` | 12 | 240.0 | `240.0 > 0` (V) | `240.0` |
| **7** | `se quantidade > 10` | `'B'` | 12 | 240.0 | `12 > 10` (V) | `Aviso: Lote com mais de 10 unidades vendidas.` |
| **8** | `ler (codigo)` | `'Z'` | 12 | 240.0 | - | - |
| **9** | `enquanto ...` | `'Z'` | 12 | 240.0 | `'Z' <> 'F'` (V) | - |
| **10** | `ler (quantidade)` | `'Z'` | 5 | 240.0 | - | - |
| **11** | `caso codigo seja` | `'Z'` | 5 | **0.0** | Cláusula `senão` | `Código de item inválido!` |
| **12** | `se valorPagar > 0` | `'Z'` | 5 | 0.0 | `0.0 > 0` (F) | *(Ramo ignorado)* |
| **13** | `ler (codigo)` | `'F'` | 5 | 0.0 | - | - |
| **14** | `enquanto ...` | `'F'` | 5 | 0.0 | `'F' <> 'F'` (F) | Laço encerrado |
| **15** | `fim` | `'F'` | 5 | 0.0 | - | Execução concluída. |
