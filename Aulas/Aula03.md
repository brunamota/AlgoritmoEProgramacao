# Aula 03: Repetições, Vetores e Modularização (Subprogramas)

## Escolhendo o Laço Certo e Consistência de Dados

Na aula anterior, utilizamos o `enquanto/faça` para processar lotes de tamanho desconhecido. Para completar o domínio das estruturas de repetição, precisamos conhecer o `para/faça` e o `repita/até`, sabendo exatamente quando aplicar cada um.

### Guia Rápido de Seleção de Laços

| Estrutura | Avaliação da Condição | Quando Utilizar? |
| --- | --- | --- |
| **`para / faça`** | Prévia (por contagem) | Quando o número de repetições ou o intervalo de variação é previamente conhecido (ex.: 30 alunos, 24 horas). |
| **`enquanto / faça`** | Prévia (lógica) | Quando o número de repetições é indefinido e o bloco pode não ser executado nenhuma vez (0 ou mais vezes). |
| **`repita / até`** | Posterior (lógica) | Quando o bloco precisa ser executado **pelo menos uma vez** (ex.: menus e validação de dados de entrada).|

#### Garantia de Consistência com `repita/até`

Sempre que um dado é lido, devemos validar se ele está dentro de um intervalo aceitável antes de processá-lo. Como a leitura precisa ocorrer ao menos uma vez, o `repita/até` é a estrutura mais indicada:

```pascal
repita
    escrever ('Informe uma temperatura válida (-50 a 60 °C):')
    ler (temp)
    se (temp < -50) ou (temp > 60)
    então escrever ('Valor fora do intervalo! Tente novamente.')
até (temp >= -50) e (temp <= 60)

```

#### Repetição com Avaliação Prévia (`enquanto / faça`)

O comando `enquanto / faça` testa a expressão lógica **antes** de executar o bloco de instruções. Enquanto a condição resultar em **verdadeiro**, o comando (simples ou composto) é repetido; se a condição já iniciar como **falsa**, o laço não é executado nenhuma vez. Para evitar *loops* infinitos, alguma variável envolvida na condição precisa ser alterada dentro do próprio laço.

```pascal
{Processa leituras até receber um valor negativo (marca de parada)}
ler (nota)
enquanto nota >= 0 faça
início
    escrever ('Nota registrada: ', nota)
    ler (nota) {Altera a variável de controle para a próxima avaliação}
fim

```

#### Repetição com Avaliação Posterior (`repita / até`)

O comando `repita / até` executa o bloco de instruções primeiro e só avalia a expressão lógica **ao final**. Se o resultado for **falso**, o laço se repete; quando for **verdadeiro**, a repetição é encerrada. Isso garante que os comandos sejam executados **pelo menos uma vez** — e dispensa o uso de `início ... fim`, pois a própria cláusula `até` delimita o bloco.

```pascal
{Executa o menu ao menos uma vez até o usuário escolher sair}
repita
    escrever ('1 - Cadastrar | 2 - Consultar | 0 - Sair')
    ler (opcao)
até opcao = 0

```

#### Garantia de Consistência com `repita / até`

Sempre que um dado é lido, devemos validar se ele está dentro de um intervalo aceitável antes de processá-lo. Como a leitura precisa ocorrer ao menos uma vez, o `repita / até` é a estrutura mais indicada para rejeitar entradas inválidas:

```pascal
repita
    escrever ('Informe uma temperatura válida (-50 a 60 °C):')
    ler (temp)
    se (temp < -50) ou (temp > 60)
    então escrever ('Valor fora do intervalo! Tente novamente.')
até (temp >= -50) e (temp <= 60)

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
var
    temperaturas: vetor [1..5] de real
    i: inteiro
início
    para i de 1 até 5 passo 1 faça
        ler (temperaturas[i])
    fimpara
fim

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
Algoritmo MonitoramentoEstacao
{LE TEMPERATURAS COM VALIDACAO, CALCULA MEDIA E IDENTIFICA PICO DE CALOR}

Constante: N = 4

Variáveis:
    temperaturas: vetor [1..N] de real
    media, maiorTemp: real
    i: inteiro

{--- FUNÇÃO: CALCULA A MÉDIA DO VETOR ---}
Função CalcularMedia: real
Parâmetro de entrada: dados (vetor [1..N] de real)
Variáveis locais:
    k (inteiro)
    soma (real)
início
    soma <- 0
    para k de 1 até N passo 1 faça
        soma <- soma + dados[k]
    fimpara
    CalcularMedia <- soma / N
fim {CalcularMedia}

{--- PROCEDIMENTO: ENCONTRA A MAIOR TEMPERATURA ---}
Procedimento EncontrarMaior
Parâmetro de entrada: dados (vetor [1..N] de real)
Parâmetro de saída: ref pico (real)
Variável local: k (inteiro)
início
    pico <- dados[1]
    para k de 2 até N passo 1 faça
        se dados[k] > pico
        então pico <- dados[k]
    fimpara
fim {EncontrarMaior}

{--- PROGRAMA PRINCIPAL ---}
início
    {1. Leitura com consistência de dados}
    para i de 1 até N passo 1 faça
        repita
            escrever ('Digite a temperatura ', i, ' (-50 a 60):')
            ler (temperaturas[i])
        até (temperaturas[i] >= -50) e (temperaturas[i] <= 60)
    fimpara

    {2. Processamento via Subprogramas}
    media <- CalcularMedia(temperaturas)
    execute EncontrarMaior(temperaturas, maiorTemp)

    {3. Saída dos resultados}
    escrever ('Temperatura Média: ', media)
    escrever ('Maior Temperatura Registrada: ', maiorTemp)
fim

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

### 1. Rastreamento do Preenchimento do Vetor

| Iteração (`i`) | Valor Lido | Validação (`-50 <= temp <= 60`) | Estado do Vetor `temperaturas` |
| --- | --- | --- | --- |
| **1** | `20.0` | Verdadeiro (sai do `repita`) | `[20.0, -, -, -]` |
| **2** | `99.0` | **Falso** (repete leitura) | `[20.0, 99.0, -, -]` *(será sobrescrito)* |
| **2** | `30.0` | Verdadeiro (sai do `repita`) | `[20.0, 30.0, -, -]` |
| **3** | `25.0` | Verdadeiro (sai do `repita`) | `[20.0, 30.0, 25.0, -]` |
| **4** | `25.0` | Verdadeiro (sai do `repita`) | `[20.0, 30.0, 25.0, 25.0]` |

### 2. Rastreamento dos Subprogramas

* **Chamada `CalcularMedia(temperaturas)`:**
* `soma` acumula: $0 \rightarrow 20.0 \rightarrow 50.0 \rightarrow 75.0 \rightarrow 100.0$.
* Retorno da função: $100.0 / 4 = \mathbf{25.0}$ (armazenado em `media`).

* **Chamada `EncontrarMaior(temperaturas, maiorTemp)`:**
* `pico` inicia com `dados[1]` = `20.0`.
* `k = 2`: `30.0 > 20.0` (V) $\rightarrow$ `pico` = `30.0`.
* `k = 3`: `25.0 > 30.0` (F) $\rightarrow$ mantém `30.0`.
* `k = 4`: `25.0 > 30.0` (F) $\rightarrow$ mantém `30.0`.
* Como `pico` é passado por referência (`ref`), `maiorTemp` no programa principal passa a valer **`30.0`**.


## 🛠️ Exercício Prático Proposto (Para o AVA / Moodle)

**Problema — Controle de Estoque Modularizado:**
Uma empresa de logística precisa controlar o estoque de **5 produtos** armazenados em um vetor de inteiros chamado `estoque`. Desenvolva um algoritmo modular em pseudolinguagem que:

1. Utilize um laço `para/faça` combinado com `repita/até` para ler a quantidade de cada produto, garantindo que nenhum valor negativo seja aceito (`estoque[i] >= 0`).
2. Crie um **Procedimento** chamado `ReporEstoque` que receba o vetor por referência e acrescente `10` unidades a cada produto.
3. Crie uma **Função** chamada `TotalItens` que receba o vetor e retorne a soma total de itens armazenados no estoque.
4. No programa principal, exiba o vetor atualizado e o total geral de itens.
5.  Realize o **teste de mesa** para as entradas: `35`, `-5` *(inválido)*, `20`, `48`, `12`, `27`.
