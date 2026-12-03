# Aula 03: Repetições, Vetores e Modularização (Subprogramas)

## Escolhendo o Laço Certo e Consistência de Dados

Na aula anterior, utilizamos o `enquanto/faça` para processar lotes de tamanho desconhecido. Para completar o domínio das estruturas de repetição, precisamos conhecer o `para/faça` e o `repita/até`, sabendo exatamente quando aplicar cada um.

### Guia Rápido de Seleção de Laços

| Estrutura | Avaliação da Condição | Quando Utilizar? |
| --- | --- | --- |
| **`para/faça`** | Prévia (por contagem) | Quando o número de repetições ou o intervalo de variação é previamente conhecido (ex.: 30 alunos, 24 horas). |
| **`enquanto/faça`** | Prévia (lógica) | Quando o número de repetições é indefinido e o bloco pode não ser executado nenhuma vez (0 ou mais vezes). |
| **`repita/até`** | Posterior (lógica) | Quando o bloco precisa ser executado **pelo menos uma vez** (ex.: menus e validação de dados de entrada).|

#### Garantia de Consistência com `repita/até`

Sempre que um dado é lido, devemos validar se ele está dentro de um intervalo aceitável antes de processá-lo. Como a leitura precisa ocorrer ao menos uma vez, o `repita/até` é a estrutura mais indicada:

```pascal
algoritmo "Consistencia_Repita"
var
   temp: real
inicio
   repita
      escreva("Informe uma temperatura valida (-50 a 60 C): ")
      leia(temp)
      se (temp < -50) ou (temp > 60) entao
         escreval("Valor fora do intervalo! Tente novamente.")
      fimse
   ate (temp >= -50) e (temp <= 60)
   
   escreval("Temperatura aceita: ", temp)
fimalgoritmo

```

#### Repetição com Avaliação Prévia (`enquanto / faça`)

O comando `enquanto / faça` testa a expressão lógica **antes** de executar o bloco de instruções. Enquanto a condição resultar em **verdadeiro**, o comando (simples ou composto) é repetido; se a condição já iniciar como **falsa**, o laço não é executado nenhuma vez. Para evitar *loops* infinitos, alguma variável envolvida na condição precisa ser alterada dentro do próprio laço.

```pascal
algoritmo "Repeticao_Enquanto"
var
   nota: real
inicio
   // Processa leituras ate receber um valor negativo (marca de parada)
   escreva("Digite uma nota (negativo para sair): ")
   leia(nota)
   
   enquanto nota >= 0 faca
      escreval("Nota registrada: ", nota)
      escreva("Digite a proxima nota (negativo para sair): ")
      leia(nota) // Altera a variavel de controle para a proxima avaliacao
   fimenquanto
fimalgoritmo

```

#### Repetição por Contagem (`para / faça`)

O comando `para / faça` é indicado quando o número de repetições (ou o intervalo de variação) é **previamente conhecido**. No próprio cabeçalho são definidos a variável de controle, seu valor inicial, o incremento (positivo ou negativo, que pode ser omitido quando for `1`) e o valor final. Como boa prática, não se deve alterar o valor da variável de controle dentro do laço, e recomenda-se o uso de constantes para definir limites fixos.

```pascal
algoritmo "Repeticao_Para"
var
   NALUNOS, contador: inteiro
   nota1, nota2, nota3, media: real
inicio
   // Le e calcula a media de 30 alunos usando um limite fixo
   NALUNOS <- 30

   para contador de 1 ate NALUNOS passo 1 faca
      escreval("--- Aluno ", contador, " ---")
      escreva("Digite a nota 1: ")
      leia(nota1)
      escreva("Digite a nota 2: ")
      leia(nota2)
      escreva("Digite a nota 3: ")
      leia(nota3)
      
      media <- (nota1 + nota2 + nota3) / 3
      escreval("Aluno ", contador, " - Media: ", media:4:2)
   fimpara
fimalgoritmo

```

## Estruturas de Dados Homogêneas — Vetores

Imagine uma estação meteorológica que registra a temperatura de hora em hora durante um dia (24 medições). Criar 24 variáveis simples (`temp1`, `temp2`, ..., `temp24`) torna o algoritmo inviável para manutenção e escalabilidade.

### 1. O que é um Vetor (Array)?

É uma estrutura de dados composta, **unidimensional** e **homogênea**, que agrupa vários elementos do **mesmo tipo** sob um único identificador. Cada posição é acessada diretamente por meio de um **índice**.

```text
Vetor: temperaturas (real)
+------+------+------+------+------+
| 22.5 | 24.0 | 26.5 | 25.0 | 21.8 |  <-- Valores armazenados
+------+------+------+------+------+
  [1]    [2]    [3]    [4]    [5]     <-- Índices (posições)

```

### 2. Declaração e Percurso com `para/faça`

A combinação natural para manipular vetores é o laço `para/faça`, utilizando a variável de controle como índice:

```pascal
algoritmo "Exemplo_Vetor"
var
   temperaturas: vetor [1..5] de real
   i: inteiro
inicio
   para i de 1 ate 5 passo 1 faca
      escreva("Digite a temperatura ", i, ": ")
      leia(temperaturas[i])
   fimpara
fimalgoritmo

```

> **Boas Práticas:** Respeite sempre os limites declarados do vetor (acessar `temperaturas[6]` em um vetor de tamanho 5 gera erro de execução) e utilize constantes (ex.: `N = 5`) para facilitar alterações futuras.
> 
> 

## Prática Guiada — Modularização com Subprogramas 

À medida que os algoritmos crescem, aplicamos a estratégia de **"dividir para conquistar"** (programação modular), quebrando o problema em módulos independentes chamados **subprogramas**.

### 1. Procedimentos vs. Funções

* **Procedimento:** Executa uma tarefa específica e é acionado por um comando próprio (`execute NomeProcedimento(...)`). Pode devolver resultados através de parâmetros passados **por referência** (`ref`).

* **Função:** Executa um cálculo e **devolve um único valor** diretamente através do seu próprio nome, podendo ser usada em atribuições ou expressões.

* **Escopo:** Prefira sempre **variáveis locais** dentro dos subprogramas e faça toda a comunicação via parâmetros, evitando variáveis globais.

### 2. Estudo de Caso Real: Monitoramento de Sensores de Temperatura

Vamos construir um sistema modular que:

1. Lê e valida 4 leituras de temperatura em um vetor (`repita/até` + `para/faça`).
2. Calcula a temperatura média usando uma **Função** (`CalcularMedia`).
3. Identifica a maior temperatura registrada usando um **Procedimento** (`EncontrarMaior`) com parâmetro de saída por referência.

### Implementação em Pseudocódigo Estruturado

```pascal
algoritmo "MonitoramentoEstacao"
// LE TEMPERATURAS COM VALIDACAO, CALCULA MEDIA E IDENTIFICA PICO DE CALOR

var
   temperaturas: vetor [1..4] de real
   media, maiorTemp: real
   i: inteiro

// --- FUNCAO: CALCULA A MEDIA DO VETOR ---
funcao CalcularMedia(): real
var
   k: inteiro
   soma: real
inicio
   soma <- 0
   para k de 1 ate 4 passo 1 faca
      soma <- soma + temperaturas[k]
   fimpara
   retorne soma / 4
fimfuncao

// --- PROCEDIMENTO: ENCONTRA A MAIOR TEMPERATURA ---
procedimento EncontrarMaior(var pico: real)
var
   k: inteiro
inicio
   pico <- temperaturas[1]
   para k de 2 ate 4 passo 1 faca
      se temperaturas[k] > pico entao
         pico <- temperaturas[k]
      fimse
   fimpara
fimprocedimento

// --- PROGRAMA PRINCIPAL ---
inicio
   // 1. Leitura com consistencia de dados
   para i de 1 ate 4 passo 1 faca
      repita
         escreva("Digite a temperatura ", i, " (-50 a 60): ")
         leia(temperaturas[i])
         se (temperaturas[i] < -50) ou (temperaturas[i] > 60) entao
            escreval("Valor invalido! Tente novamente.")
         fimse
      ate (temperaturas[i] >= -50) e (temperaturas[i] <= 60)
   fimpara

   // 2. Processamento via Subprogramas
   media <- CalcularMedia()
   EncontrarMaior(maiorTemp)

   // 3. Saida dos resultados
   escreval("")
   escreval("Temperatura Media: ", media:4:2)
   escreval("Maior Temperatura Registrada: ", maiorTemp:4:2)
fimalgoritmo
```

### Fluxo de Chamadas

```mermaid
flowchart LR
    A[Programa Principal] -->|1. Passa vetor por valor| B[Função CalcularMedia]
    B -->|2. Retorna média| A
    A -->|3. Passa vetor + ref maiorTemp| C[Procedimento EncontrarMaior]
    C -->|4. Atualiza maiorTemp e retorna| A

```

## Teste de Mesa e Encerramento

Vamos simular a execução do algoritmo com as seguintes entradas digitadas pelo usuário: `20.0`, `99.0` *(inválida)*, `30.0`, `25.0`, `25.0`.

### Rastreamento do Preenchimento do Vetor

| Iteração (`i`) | Valor Lido | Validação (`-50 <= temp <= 60`) | Estado do Vetor `temperaturas` |
| --- | --- | --- | --- |
| **1** | `20.0` | Verdadeiro (sai do `repita`) | `[20.0, -, -, -]` |
| **2** | `99.0` | **Falso** (repete leitura) | `[20.0, 99.0, -, -]` *(será sobrescrito)* |
| **2** | `30.0` | Verdadeiro (sai do `repita`) | `[20.0, 30.0, -, -]` |
| **3** | `25.0` | Verdadeiro (sai do `repita`) | `[20.0, 30.0, 25.0, -]` |
| **4** | `25.0` | Verdadeiro (sai do `repita`) | `[20.0, 30.0, 25.0, 25.0]` |
