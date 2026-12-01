# Guia de estudos -- Prova prática de programação em C

**Material de revisão dos cinco programas**

Este guia foi organizado para ajudar a entender a lógica dos programas,
e não decorar cada linha. A ideia é reconhecer a função de cada bloco,
saber por que ele existe e conseguir reconstruí-lo caso um trecho seja
retirado na prova.

## Como estudar

Para cada programa: 1. Leia o objetivo geral. 2. Estude a explicação por
blocos. 3. Leia o código comentado acompanhando a explicação. 4. Tente
explicar em voz alta o que cada parte faz. 5. Treine reconstruir os
trechos destacados sem olhar.

------------------------------------------------------------------------

# Código 1 -- Cadastro e análise de alunos

## Objetivo do programa

Cadastrar 10 alunos, armazenar matrícula, nome e notas, calcular a média
individual, identificar aprovação ou reprovação, calcular a média geral
da turma e encontrar as maiores e menores médias.

## Lógica por partes

### 1. Estrutura `Aluno`

A `struct Aluno` agrupa os dados que pertencem a um mesmo aluno:
matrícula, nome, duas notas e média. Assim, cada posição do vetor
representa um aluno completo.

### 2. Função `calcularMedia`

Recebe duas notas, calcula a média aritmética e devolve o resultado com
`return`. O tipo `float` indica que a função devolve um número que pode
ter casas decimais.

### 3. Vetor e variáveis de controle

`struct Aluno alunos[10]` reserva espaço para dez estruturas. `soma`
acumula as médias; `mediaGeral` guarda a média da turma; `maior` e
`menor` guardam os índices dos alunos com maior e menor média; `acima`
conta quantos alunos superaram a média geral.

### 4. Primeiro `for`: cadastro e cálculo

O laço percorre as posições de 0 a 9. Em cada repetição, o programa
recebe os dados do aluno atual, chama a função de média, adiciona o
resultado à soma e compara a média atual com as médias já registradas
como maior e menor.

A condição `i == 0` faz o primeiro aluno ser a referência inicial.
Depois disso, as comparações atualizam os índices quando aparece uma
média maior ou menor.

### 5. Média geral

Depois que todos os alunos foram cadastrados, a soma das médias é
dividida por 10. Isso só é feito depois do primeiro laço porque
precisamos conhecer todas as médias individuais.

### 6. Segundo `for`: resultados

O segundo laço percorre os alunos novamente. Mostra nome e média,
verifica aprovação (`média >= 6`) e incrementa `acima` quando a média
individual é maior que a média geral.

### 7. Resumo final

Os índices `maior` e `menor` são usados para acessar o nome e a média
dos alunos correspondentes. O programa também exibe a média geral e o
contador de alunos acima dela.

## Código completo comentado

``` c
#include <stdio.h>

// Agrupa os dados de cada aluno em uma única estrutura.
struct Aluno {
    int matricula;
    char nome[50];
    float nota1, nota2, media;
};

// Recebe duas notas e devolve a média calculada.
float calcularMedia(float n1, float n2) {
    return (n1 + n2) / 2;
}

int main() {
    // Vetor com espaço para 10 alunos.
    struct Aluno alunos[10];

    // Variáveis para acumular as médias e guardar resultados.
    float soma = 0, mediaGeral;
    int maior = 0, menor = 0, acima = 0;

    // Cadastra os 10 alunos.
    for (int i = 0; i < 10; i++) {
        printf("\\n--- Cadastro do aluno %d ---\\n", i + 1);

        printf("Matrícula: ");
        scanf("%d", &alunos[i].matricula);

        printf("Nome: ");
        scanf(" %49[^\\n]", alunos[i].nome);

        printf("Nota 1: ");
        scanf("%f", &alunos[i].nota1);

        printf("Nota 2: ");
        scanf("%f", &alunos[i].nota2);

        // Calcula a média do aluno atual e armazena na estrutura.
        alunos[i].media = calcularMedia(alunos[i].nota1, alunos[i].nota2);

        // Acumula as médias para calcular a média geral depois.
        soma += alunos[i].media;

        // O primeiro aluno vira a referência inicial.
        // Depois, o índice é atualizado se surgir uma média maior.
        if (i == 0 || alunos[i].media > alunos[maior].media)
            maior = i;

        // Mesma lógica, procurando a menor média.
        if (i == 0 || alunos[i].media < alunos[menor].media)
            menor = i;
    }

    // Calcula a média geral da turma depois de cadastrar todos.
    mediaGeral = soma / 10;

    printf("\\n--- RESULTADO DA TURMA ---\\n");

    // Percorre novamente os alunos para apresentar os resultados.
    for (int i = 0; i < 10; i++) {
        printf("\\nAluno: %s\\n", alunos[i].nome);
        printf("Média: %.2f\\n", alunos[i].media);

        // Decide a situação do aluno de acordo com a média mínima.
        if (alunos[i].media >= 6)
            printf("Situação: Aprovado\\n");
        else
            printf("Situação: Reprovado\\n");

        // Conta os alunos cuja média supera a média geral.
        if (alunos[i].media > mediaGeral)
            acima++;
    }

    // Usa os índices encontrados para mostrar os alunos extremos.
    printf("\\nMaior média: %s (%.2f)\\n",
           alunos[maior].nome, alunos[maior].media);

    printf("Menor média: %s (%.2f)\\n",
           alunos[menor].nome, alunos[menor].media);

    printf("Média geral: %.2f\\n", mediaGeral);
    printf("Alunos acima da média geral: %d\\n", acima);

    return 0;
}
```

## Trechos que você precisa saber reconstruir

-   Definir a `struct Aluno` com os campos corretos.
-   Declarar `struct Aluno alunos[10]`.
-   Fazer o `for` de cadastro.
-   Chamar `calcularMedia` passando as duas notas do aluno atual.
-   Acumular com `soma += alunos[i].media`.
-   Comparar maior e menor usando os índices.
-   Fazer a condição de aprovação.
-   Incrementar o contador com `acima++`.

## Atenção

`maior` e `menor` guardam posições do vetor, não as médias diretamente.
Por exemplo, `maior = 3` significa que o aluno da posição 3 tem a maior
média encontrada.

------------------------------------------------------------------------

# Código 2 -- Cadastro e folha de pagamento de funcionários

## Objetivo do programa

Cadastrar oito funcionários, calcular o salário líquido considerando
horas extras, mostrar os salários e identificar o funcionário com maior
salário líquido, além de calcular o custo total da folha.

## Lógica por partes

### 1. Estrutura `Funcionario`

Agrupa código, nome, cargo, salário-base, quantidade de horas extras e
salário líquido.

### 2. Função `calcularSalario`

A função recebe o salário-base e a quantidade de horas extras.

O cálculo é feito em etapas: 1. Divide o salário-base por 160 para
encontrar o valor de uma hora normal. 2. Multiplica o valor da hora por
1,5 e pela quantidade de horas extras. 3. Soma o valor das horas extras
ao salário-base, obtendo o valor bruto. 4. Multiplica o bruto por 0,90,
considerando um desconto de 10%.

O `return` devolve o resultado final. A regra de 160 horas, adicional de
50% e desconto de 10% é a regra adotada pelo próprio exercício.

### 3. Vetor e variáveis

O vetor `funcionarios[8]` guarda oito funcionários. `soma` acumula os
salários líquidos. `maior` guarda o índice do funcionário com o maior
salário líquido.

### 4. Cadastro e cálculo

O `for` cadastra cada funcionário. Depois de receber os dados, chama
`calcularSalario`, armazena o resultado em `salarioLiquido`, soma esse
salário ao total e verifica se ele supera o maior salário encontrado.

### 5. Folha de pagamento

Outro `for` percorre os funcionários e exibe nome, cargo e salário
líquido. No final, o programa apresenta o maior salário e o custo total
da folha.

## Código completo comentado

``` c
#include <stdio.h>

// Agrupa os dados de cada funcionário.
struct Funcionario {
    int codigo;
    char nome[50];
    char cargo[50];
    float salarioBase;
    int horasExtras;
    float salarioLiquido;
};

// Calcula o salário líquido com as regras definidas no exercício.
float calcularSalario(float salario, int horas) {
    // Calcula o valor de uma hora normal considerando 160 horas.
    float valorHora = salario / 160;

    // Hora extra recebe adicional de 50%.
    float extra = valorHora * 1.5 * horas;

    // Soma salário-base e horas extras para obter o bruto.
    float bruto = salario + extra;

    // Aplica desconto de 10% e devolve o valor líquido.
    return bruto * 0.90;
}

int main() {
    // Vetor para armazenar oito funcionários.
    struct Funcionario funcionarios[8];

    // Acumula o custo total e guarda o índice do maior salário.
    float soma = 0;
    int maior = 0;

    // Cadastra os funcionários e calcula seus salários.
    for (int i = 0; i < 8; i++) {
        printf("\\n--- Funcionário %d ---\\n", i + 1);

        printf("Código: ");
        scanf("%d", &funcionarios[i].codigo);

        printf("Nome: ");
        scanf(" %49[^\\n]", funcionarios[i].nome);

        printf("Cargo: ");
        scanf(" %49[^\\n]", funcionarios[i].cargo);

        printf("Salário-base: ");
        scanf("%f", &funcionarios[i].salarioBase);

        printf("Horas extras: ");
        scanf("%d", &funcionarios[i].horasExtras);

        // Chama a função e guarda o salário líquido do funcionário.
        funcionarios[i].salarioLiquido =
            calcularSalario(funcionarios[i].salarioBase,
                            funcionarios[i].horasExtras);

        // Soma o salário líquido ao custo acumulado da folha.
        soma += funcionarios[i].salarioLiquido;

        // Primeiro funcionário é a referência inicial.
        // Atualiza o índice se encontrar salário líquido maior.
        if (i == 0 || funcionarios[i].salarioLiquido >
                      funcionarios[maior].salarioLiquido)
            maior = i;
    }

    printf("\\n--- FOLHA DE PAGAMENTO ---\\n");

    // Exibe os dados salariais de todos os funcionários.
    for (int i = 0; i < 8; i++) {
        printf("\\nNome: %s\\n", funcionarios[i].nome);
        printf("Cargo: %s\\n", funcionarios[i].cargo);
        printf("Salário líquido: R$ %.2f\\n",
               funcionarios[i].salarioLiquido);
    }

    // Exibe o funcionário de maior salário líquido.
    printf("\\nMaior salário líquido: %s - R$ %.2f\\n",
           funcionarios[maior].nome,
           funcionarios[maior].salarioLiquido);

    // Exibe a soma dos salários líquidos.
    printf("Custo total da folha: R$ %.2f\\n", soma);

    return 0;
}
```

## Trechos que você precisa saber reconstruir

-   Criar a estrutura `Funcionario`.
-   Entender os parâmetros da função `calcularSalario`.
-   Fazer o cálculo em etapas: hora normal, hora extra, bruto e líquido.
-   Chamar a função e armazenar o retorno.
-   Acumular os salários.
-   Encontrar o índice do maior salário.

## Atenção

A função recebe dois valores: `salario` e `horas`. Quando é chamada, os
argumentos enviados são o salário-base e as horas extras do funcionário
da posição atual.

------------------------------------------------------------------------

# Código 3 -- Sistema de estoque de uma papelaria

## Objetivo do programa

Cadastrar produtos, listar o estoque, repor quantidades, registrar
vendas, consultar produtos e calcular o valor total armazenado em
estoque.

## Lógica por partes

### 1. Estrutura `Produto`

Cada produto possui código, nome, preço e quantidade disponível.

### 2. Função `buscar`

Recebe o vetor de produtos, a quantidade de produtos cadastrados e o
código procurado.

Percorre somente os produtos cadastrados. Se encontrar o código, devolve
a posição com `return i`. Se terminar a busca sem encontrar, devolve
`-1`.

O valor `-1` funciona como sinal de que o produto não foi encontrado.

### 3. Funções `repor` e `vender`

As duas recebem um ponteiro para uma estrutura `Produto` e uma
quantidade.

-   `repor` aumenta o estoque.
-   `vender` diminui o estoque.

O operador `->` acessa um campo da estrutura por meio de um ponteiro.
Assim, `p->quantidade` acessa a quantidade do produto apontado por `p`.

Como o endereço do produto é enviado, a alteração acontece diretamente
no produto original.

### 4. Menu com `do/while` e `switch`

O `do/while` mantém o menu funcionando até que a opção seja zero. O
`switch` escolhe qual operação será executada de acordo com a opção
digitada. Cada `case` representa uma opção e o `break` encerra aquele
caso para não continuar executando os próximos.

### 5. Cadastro

Antes de cadastrar, verifica se o limite de 15 produtos foi atingido.
Depois, verifica se o código já existe usando `buscar`. Se estiver
livre, preenche os campos na posição `total` e incrementa `total`.

O incremento só acontece depois de cadastrar os dados, fazendo a próxima
inclusão usar a próxima posição livre.

### 6. Reposição e venda

O programa procura o produto pelo código. Se encontrar, recebe a
quantidade e valida se é positiva. Na venda, também verifica se a
quantidade não ultrapassa o estoque disponível.

### 7. Valor total em estoque

Para cada produto, calcula `preço * quantidade`. Esse resultado é somado
em `valor`. A variável `maior` guarda o maior valor individual de
estoque e `indice` guarda a posição do produto correspondente.

## Código completo comentado

``` c
#include <stdio.h>

// Dados que pertencem a cada produto.
struct Produto {
    int codigo;
    char nome[50];
    float preco;
    int quantidade;
};

// Procura um código entre os produtos já cadastrados.
// Devolve a posição se encontrar ou -1 se não encontrar.
int buscar(struct Produto p[], int total, int codigo) {
    for (int i = 0; i < total; i++) {
        if (p[i].codigo == codigo)
            return i;
    }
    return -1;
}

// Recebe o endereço do produto e aumenta sua quantidade.
void repor(struct Produto *p, int qtd) {
    p->quantidade += qtd;
}

// Recebe o endereço do produto e diminui sua quantidade.
void vender(struct Produto *p, int qtd) {
    p->quantidade -= qtd;
}

int main() {
    // Capacidade máxima de 15 produtos.
    struct Produto produtos[15];

    // total indica quantos produtos foram cadastrados.
    int total = 0, opcao, codigo, qtd, pos;

    // Variáveis usadas no cálculo do valor em estoque.
    float valor, maior;
    int indice;

    // Mantém o menu ativo até a opção 0.
    do {
        printf("\\n--- PAPELARIA ---\\n");
        printf("1 - Cadastrar produto\\n");
        printf("2 - Listar produtos\\n");
        printf("3 - Repor estoque\\n");
        printf("4 - Registrar venda\\n");
        printf("5 - Consultar produto\\n");
        printf("6 - Valor total em estoque\\n");
        printf("0 - Sair\\n");
        printf("Opção: ");
        scanf("%d", &opcao);

        // Escolhe a operação conforme a opção digitada.
        switch (opcao) {
            case 1:
                // Impede ultrapassar a capacidade do vetor.
                if (total == 15) {
                    printf("Limite de produtos atingido!\\n");
                    break;
                }

                printf("Código: ");
                scanf("%d", &codigo);

                // Não permite cadastrar um código repetido.
                if (buscar(produtos, total, codigo) != -1) {
                    printf("Código já cadastrado!\\n");
                    break;
                }

                // Preenche a próxima posição livre.
                produtos[total].codigo = codigo;

                printf("Nome: ");
                scanf(" %49[^\\n]", produtos[total].nome);

                printf("Preço: ");
                scanf("%f", &produtos[total].preco);

                printf("Quantidade: ");
                scanf("%d", &produtos[total].quantidade);

                // Atualiza a quantidade de produtos cadastrados.
                total++;
                break;

            case 2:
                // Percorre e exibe todos os produtos cadastrados.
                for (int i = 0; i < total; i++) {
                    printf("\\nCódigo: %d\\n", produtos[i].codigo);
                    printf("Nome: %s\\n", produtos[i].nome);
                    printf("Preço: R$ %.2f\\n", produtos[i].preco);
                    printf("Estoque: %d\\n", produtos[i].quantidade);
                }
                break;

            case 3:
                printf("Código do produto: ");
                scanf("%d", &codigo);

                // Guarda a posição do produto encontrado.
                pos = buscar(produtos, total, codigo);

                if (pos != -1) {
                    printf("Quantidade para repor: ");
                    scanf("%d", &qtd);

                    // Só aceita reposição positiva.
                    if (qtd > 0)
                        repor(&produtos[pos], qtd);
                    else
                        printf("Quantidade inválida!\\n");
                } else {
                    printf("Produto não encontrado!\\n");
                }
                break;

            case 4:
                printf("Código do produto: ");
                scanf("%d", &codigo);

                pos = buscar(produtos, total, codigo);

                if (pos != -1) {
                    printf("Quantidade vendida: ");
                    scanf("%d", &qtd);

                    // Confere se a quantidade é positiva e cabe no estoque.
                    if (qtd > 0 && qtd <= produtos[pos].quantidade) {
                        vender(&produtos[pos], qtd);
                        printf("Venda realizada!\\n");
                    } else {
                        printf("Estoque insuficiente ou quantidade inválida!\\n");
                    }
                } else {
                    printf("Produto não encontrado!\\n");
                }
                break;

            case 5:
                printf("Código do produto: ");
                scanf("%d", &codigo);

                pos = buscar(produtos, total, codigo);

                // Exibe os dados se o produto existir.
                if (pos != -1) {
                    printf("Nome: %s\\n", produtos[pos].nome);
                    printf("Preço: R$ %.2f\\n", produtos[pos].preco);
                    printf("Estoque: %d\\n", produtos[pos].quantidade);
                } else {
                    printf("Produto não encontrado!\\n");
                }
                break;

            case 6:
                // Não há o que calcular se não existir produto cadastrado.
                if (total == 0) {
                    printf("Nenhum produto cadastrado!\\n");
                    break;
                }

                // Inicializa o acumulador e o maior valor.
                valor = 0;
                maior = -1;

                for (int i = 0; i < total; i++) {
                    // Valor financeiro do estoque deste produto.
                    float totalProduto =
                        produtos[i].preco * produtos[i].quantidade;

                    // Soma o valor deste produto ao total geral.
                    valor += totalProduto;

                    // Guarda o maior valor individual e sua posição.
                    if (totalProduto > maior) {
                        maior = totalProduto;
                        indice = i;
                    }
                }

                printf("Valor total em estoque: R$ %.2f\\n", valor);
                printf("Produto com maior valor em estoque: %s\\n",
                       produtos[indice].nome);
                break;

            case 0:
                printf("Programa encerrado.\\n");
                break;

            default:
                // Executado quando a opção não corresponde a nenhum caso.
                printf("Opção inválida!\\n");
        }

    } while (opcao != 0);

    return 0;
}
```

## Trechos que você precisa saber reconstruir

-   Função de busca com `return i` e `return -1`.
-   Diferença entre `.` e `->`.
-   Função `void` que modifica a estrutura por ponteiro.
-   Menu com `do/while` e `switch`.
-   Verificação de código duplicado.
-   Incremento de `total` após cadastrar.
-   Condição para impedir venda maior que o estoque.
-   Cálculo de preço multiplicado pela quantidade.
-   Acumulador e busca do maior valor.

## Atenção especial: ponteiro, endereço e `->`

Compare:

``` c
produtos[pos].quantidade
```

Acessa o campo diretamente pela estrutura.

``` c
&produtos[pos]
```

Envia o endereço da estrutura.

``` c
struct Produto *p
```

Declara um ponteiro que pode guardar o endereço de uma estrutura
`Produto`.

``` c
p->quantidade
```

Acessa o campo `quantidade` por meio do ponteiro.

Uma função `void` não devolve um valor com `return`, mas pode modificar
dados recebidos por endereço.

------------------------------------------------------------------------

# Código 4 -- Sistema de controle de vendas

## Objetivo do programa

Cadastrar produtos, registrar vendas, atualizar o estoque e consultar o
faturamento total e o produto com maior faturamento.

## Lógica por partes

### 1. Duas estruturas diferentes

`Produto` guarda os dados do produto e o estoque atual. `Venda` guarda
os dados de cada operação de venda: código do produto, quantidade
vendida e valor total daquela venda.

Essa separação é importante: um produto pode aparecer em várias vendas.
Por isso, existe um vetor de produtos e outro vetor de vendas.

### 2. Função `buscar`

Procura o código do produto no vetor de produtos cadastrados. Devolve o
índice encontrado ou `-1` se não existir.

### 3. Função `atualizarEstoque`

Recebe um ponteiro para o produto e a quantidade vendida. Usa
`p->estoque -= qtd` para diminuir o estoque original.

### 4. Cadastro de produtos

Verifica o limite de dez produtos, solicita o código, impede duplicidade
com `buscar`, recebe nome, preço e estoque e incrementa `totalProdutos`.

### 5. Registro de venda

Primeiro, verifica se ainda há espaço no vetor de vendas. Depois,
procura o produto pelo código. Se ele existir, solicita a quantidade e
verifica se é positiva e se há estoque suficiente.

Se tudo estiver correto: - Registra o código do produto na venda. -
Registra a quantidade vendida. - Calcula o valor daquela venda
(`preço * quantidade`). - Atualiza o estoque. - Exibe o valor da
venda. - Incrementa `totalVendas`.

### 6. Consulta de faturamento: dois `for` aninhados

O laço externo percorre cada produto. Para cada produto, o laço interno
percorre todas as vendas e verifica quais possuem o mesmo código.

Quando o código da venda corresponde ao código do produto, o valor
daquela venda é somado a `totalProduto`.

Depois de examinar as vendas daquele produto, o programa: - Adiciona
`totalProduto` ao faturamento geral. - Compara o faturamento do produto
com o maior já encontrado. - Atualiza `maior` e `indice` quando
necessário.

No fim, exibe o faturamento total, o produto com maior faturamento e o
faturamento desse produto.

## Código completo comentado

``` c
#include <stdio.h>

// Guarda os dados e o estoque atual de cada produto.
struct Produto {
    int codigo;
    char nome[50];
    float preco;
    int estoque;
};

// Guarda uma operação de venda.
struct Venda {
    int codigoProduto;
    int quantidade;
    float valorTotal;
};

// Procura um produto pelo código e devolve sua posição ou -1.
int buscar(struct Produto p[], int total, int codigo) {
    for (int i = 0; i < total; i++) {
        if (p[i].codigo == codigo)
            return i;
    }
    return -1;
}

// Atualiza o estoque original por meio de um ponteiro.
void atualizarEstoque(struct Produto *p, int qtd) {
    p->estoque -= qtd;
}

int main() {
    // Vetores independentes para produtos e vendas.
    struct Produto produtos[10];
    struct Venda vendas[20];

    // Controlam quantos registros realmente foram cadastrados.
    int totalProdutos = 0, totalVendas = 0;

    int opcao, codigo, qtd, pos, indice;
    float faturamento, maior;

    // Repete o menu até o usuário escolher sair.
    do {
        printf("\\n--- CONTROLE DE VENDAS ---\\n");
        printf("1 - Cadastrar produto\\n");
        printf("2 - Registrar venda\\n");
        printf("3 - Consultar faturamento\\n");
        printf("0 - Sair\\n");
        printf("Opção: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                // Verifica se o vetor de produtos está cheio.
                if (totalProdutos == 10) {
                    printf("Limite de produtos atingido!\\n");
                    break;
                }

                printf("Código: ");
                scanf("%d", &codigo);

                // Impede códigos repetidos.
                if (buscar(produtos, totalProdutos, codigo) != -1) {
                    printf("Código já cadastrado!\\n");
                    break;
                }

                // Preenche a próxima posição livre do vetor.
                produtos[totalProdutos].codigo = codigo;

                printf("Nome: ");
                scanf(" %49[^\\n]", produtos[totalProdutos].nome);

                printf("Preço: ");
                scanf("%f", &produtos[totalProdutos].preco);

                printf("Estoque: ");
                scanf("%d", &produtos[totalProdutos].estoque);

                // Confirma que mais um produto foi cadastrado.
                totalProdutos++;
                break;

            case 2:
                // Verifica se o vetor de vendas está cheio.
                if (totalVendas == 20) {
                    printf("Limite de vendas atingido!\\n");
                    break;
                }

                printf("Código do produto: ");
                scanf("%d", &codigo);

                // Procura o produto para a venda.
                pos = buscar(produtos, totalProdutos, codigo);

                if (pos == -1) {
                    printf("Produto não encontrado!\\n");
                    break;
                }

                printf("Quantidade vendida: ");
                scanf("%d", &qtd);

                // Impede quantidade inválida ou maior que o estoque.
                if (qtd <= 0 || qtd > produtos[pos].estoque) {
                    printf("Estoque insuficiente ou quantidade inválida!\\n");
                    break;
                }

                // Registra os dados da venda na próxima posição livre.
                vendas[totalVendas].codigoProduto = codigo;
                vendas[totalVendas].quantidade = qtd;

                // Calcula o valor da venda usando preço vezes quantidade.
                vendas[totalVendas].valorTotal = produtos[pos].preco * qtd;

                // Atualiza o estoque do produto vendido.
                atualizarEstoque(&produtos[pos], qtd);

                printf("Venda registrada! Valor: R$ %.2f\\n",
                       vendas[totalVendas].valorTotal);

                // Só incrementa depois de registrar a venda com sucesso.
                totalVendas++;
                break;

            case 3:
                // Sem produtos, não há relatório para calcular.
                if (totalProdutos == 0) {
                    printf("Nenhum produto cadastrado!\\n");
                    break;
                }

                // Inicializa os valores usados no relatório.
                faturamento = 0;
                maior = 0;
                indice = 0;

                // Laço externo: analisa um produto por vez.
                for (int i = 0; i < totalProdutos; i++) {
                    float totalProduto = 0;

                    // Laço interno: procura todas as vendas deste produto.
                    for (int j = 0; j < totalVendas; j++) {
                        if (vendas[j].codigoProduto == produtos[i].codigo)
                            totalProduto += vendas[j].valorTotal;
                    }

                    // Soma o faturamento deste produto ao faturamento geral.
                    faturamento += totalProduto;

                    // Guarda o produto com maior faturamento acumulado.
                    if (totalProduto > maior) {
                        maior = totalProduto;
                        indice = i;
                    }
                }

                printf("Faturamento total: R$ %.2f\\n", faturamento);
                printf("Produto com maior faturamento: %s\\n",
                       produtos[indice].nome);
                printf("Faturamento do produto: R$ %.2f\\n", maior);
                break;

            case 0:
                printf("Programa encerrado.\\n");
                break;

            default:
                printf("Opção inválida!\\n");
        }

    } while (opcao != 0);

    return 0;
}
```

## Trechos que você precisa saber reconstruir

-   Diferença entre as estruturas `Produto` e `Venda`.
-   Declaração dos dois vetores.
-   Função de busca.
-   Atualização do estoque por ponteiro.
-   Validação de produto e quantidade antes de registrar venda.
-   Cálculo do valor da venda.
-   Incremento de `totalVendas` somente depois do registro.
-   Dois `for` aninhados para relacionar produtos e vendas.
-   Acumulador de faturamento por produto e geral.
-   Identificação do produto com maior faturamento.

## Atenção especial: por que existem dois `for`?

Imagine que existem três produtos e cinco vendas. O programa precisa
descobrir quanto cada produto faturou.

O laço externo escolhe um produto. O interno examina todas as vendas
para encontrar as que pertencem a esse produto. Quando os códigos
coincidem, soma o valor da venda ao faturamento daquele produto.

O teste fundamental é:

``` c
if (vendas[j].codigoProduto == produtos[i].codigo)
```

Ele relaciona uma venda ao produto correspondente.

------------------------------------------------------------------------

# Código 5 -- Sistema de consultas médicas

## Objetivo do programa

Cadastrar pacientes, registrar consultas com datas e descrições,
pesquisar consultas por paciente, listar consultas em uma data
específica e descobrir qual paciente teve mais atendimentos.

## Lógica por partes

### 1. Estruturas `Data`, `Paciente` e `Consulta`

O programa separa as informações em três estruturas:

-   `Data`: dia, mês e ano.
-   `Paciente`: código e nome.
-   `Consulta`: paciente, data e descrição do atendimento.

A estrutura `Consulta` contém outras estruturas dentro dela. Isso é
chamado de estrutura aninhada.

Por exemplo, para acessar o nome do paciente armazenado em uma consulta,
usamos `consultas[i].paciente.nome`. Para acessar o dia, usamos
`consultas[i].data.dia`.

### 2. Função `buscar`

Recebe o vetor de pacientes, a quantidade cadastrada e o código
procurado. Percorre os pacientes e devolve a posição se encontrar o
código. Caso contrário, devolve `-1`.

### 3. Vetores e contadores

`pacientes[15]` armazena até 15 pacientes. `consultas[30]` armazena até
30 consultas. `contador[15]` guarda quantas consultas cada paciente
possui.

`totalPacientes` e `totalConsultas` indicam quantos registros foram
efetivamente cadastrados. Eles são importantes porque nem todas as
posições dos vetores necessariamente estão ocupadas.

### 4. Cadastro de paciente

Verifica o limite, recebe o código, impede códigos duplicados com a
função `buscar`, recebe o nome e incrementa `totalPacientes`.

### 5. Registro de consulta

Verifica o limite de consultas, procura o paciente pelo código e impede
registrar consulta para um paciente inexistente.

Depois, copia a estrutura do paciente encontrado para o campo `paciente`
da nova consulta. Em seguida, recebe dia, mês, ano e descrição. Ao
terminar, incrementa `totalConsultas`.

A atribuição `consultas[totalConsultas].paciente = pacientes[pos]` copia
os campos da estrutura de paciente para dentro da estrutura de consulta.

### 6. Pesquisa de consultas por paciente

Primeiro, procura o paciente. Se ele existir, define `achou = 0`, que
significa que ainda não encontrou consultas.

Percorre as consultas e compara o código do paciente armazenado em cada
consulta com o código pesquisado. Quando encontra, mostra os dados e
define `achou = 1`.

Depois do laço, se `achou` continuar igual a zero, informa que nenhuma
consulta foi encontrada.

### 7. Listagem por data

O `case 4` cria uma variável local `struct Data data`. Recebe dia, mês e
ano e percorre as consultas.

A consulta só corresponde à data pesquisada se as três partes
coincidirem ao mesmo tempo. Por isso, usa `&&`, que significa E.

### 8. Quantidade de consultas por paciente

Primeiro, para cada paciente, zera seu contador. Depois, percorre todas
as consultas e compara o código do paciente de cada consulta com o
código do paciente atual.

Quando os códigos coincidem, incrementa `contador[i]`.

Após contar as consultas de todos os pacientes, outro laço mostra os
resultados e encontra o índice do paciente com mais atendimentos.

## Código completo comentado

``` c
#include <stdio.h>

// Representa uma data dividida em dia, mês e ano.
struct Data {
    int dia, mes, ano;
};

// Armazena os dados básicos de um paciente.
struct Paciente {
    int codigo;
    char nome[50];
};

// Cada consulta guarda uma cópia dos dados do paciente,
// uma data e a descrição do atendimento.
struct Consulta {
    struct Paciente paciente;
    struct Data data;
    char descricao[100];
};

// Procura um paciente pelo código.
// Devolve a posição encontrada ou -1 se não encontrar.
int buscar(struct Paciente p[], int total, int codigo) {
    for (int i = 0; i < total; i++) {
        if (p[i].codigo == codigo)
            return i;
    }
    return -1;
}

int main() {
    // Vetor para até 15 pacientes e até 30 consultas.
    struct Paciente pacientes[15];
    struct Consulta consultas[30];

    // Guarda quantas consultas cada paciente possui.
    int contador[15];

    // Quantidades de registros realmente cadastrados.
    int totalPacientes = 0, totalConsultas = 0;

    int opcao, codigo, pos, maior, achou;

    // Mantém o sistema em funcionamento até escolher sair.
    do {
        printf("\\n--- SISTEMA DE CONSULTAS ---\\n");
        printf("1 - Cadastrar paciente\\n");
        printf("2 - Registrar consulta\\n");
        printf("3 - Pesquisar consultas por paciente\\n");
        printf("4 - Listar consultas por data\\n");
        printf("5 - Consultas por paciente\\n");
        printf("0 - Sair\\n");
        printf("Opção: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                // Verifica se há espaço para outro paciente.
                if (totalPacientes == 15) {
                    printf("Limite de pacientes atingido!\\n");
                    break;
                }

                printf("Código: ");
                scanf("%d", &codigo);

                // Não permite repetir um código já cadastrado.
                if (buscar(pacientes, totalPacientes, codigo) != -1) {
                    printf("Código já cadastrado!\\n");
                    break;
                }

                // Armazena os dados na próxima posição livre.
                pacientes[totalPacientes].codigo = codigo;

                printf("Nome: ");
                scanf(" %49[^\\n]", pacientes[totalPacientes].nome);

                // Atualiza a quantidade de pacientes cadastrados.
                totalPacientes++;
                break;

            case 2:
                // Verifica se há espaço para outra consulta.
                if (totalConsultas == 30) {
                    printf("Limite de consultas atingido!\\n");
                    break;
                }

                printf("Código do paciente: ");
                scanf("%d", &codigo);

                // Procura o paciente que será associado à consulta.
                pos = buscar(pacientes, totalPacientes, codigo);

                if (pos == -1) {
                    printf("Paciente não encontrado!\\n");
                    break;
                }

                // Copia a estrutura do paciente para dentro da consulta.
                consultas[totalConsultas].paciente = pacientes[pos];

                // Recebe a data da consulta.
                printf("Dia: ");
                scanf("%d", &consultas[totalConsultas].data.dia);

                printf("Mês: ");
                scanf("%d", &consultas[totalConsultas].data.mes);

                printf("Ano: ");
                scanf("%d", &consultas[totalConsultas].data.ano);

                // Recebe a descrição do atendimento.
                printf("Descrição do atendimento: ");
                scanf(" %99[^\\n]", consultas[totalConsultas].descricao);

                // Confirma o registro da consulta.
                totalConsultas++;
                printf("Consulta registrada!\\n");
                break;

            case 3:
                printf("Código do paciente: ");
                scanf("%d", &codigo);

                // Confere se o paciente existe.
                pos = buscar(pacientes, totalPacientes, codigo);

                if (pos == -1) {
                    printf("Paciente não encontrado!\\n");
                    break;
                }

                // Começa considerando que nenhuma consulta foi encontrada.
                achou = 0;

                // Percorre todas as consultas registradas.
                for (int i = 0; i < totalConsultas; i++) {
                    // Verifica se a consulta pertence ao código pesquisado.
                    if (consultas[i].paciente.codigo == codigo) {
                        printf("\\nPaciente: %s\\n",
                               consultas[i].paciente.nome);

                        printf("Data: %02d/%02d/%d\\n",
                               consultas[i].data.dia,
                               consultas[i].data.mes,
                               consultas[i].data.ano);

                        printf("Descrição: %s\\n",
                               consultas[i].descricao);

                        // Marca que pelo menos uma consulta foi encontrada.
                        achou = 1;
                    }
                }

                // Se continuou em zero, não havia consulta para esse paciente.
                if (achou == 0)
                    printf("Nenhuma consulta encontrada.\\n");
                break;

            case 4: {
                // Variável local usada para guardar a data pesquisada.
                struct Data data;

                printf("Dia: ");
                scanf("%d", &data.dia);

                printf("Mês: ");
                scanf("%d", &data.mes);

                printf("Ano: ");
                scanf("%d", &data.ano);

                achou = 0;

                // Procura consultas que tenham a mesma data.
                for (int i = 0; i < totalConsultas; i++) {
                    // As três partes da data precisam ser iguais.
                    if (consultas[i].data.dia == data.dia &&
                        consultas[i].data.mes == data.mes &&
                        consultas[i].data.ano == data.ano) {

                        printf("\\nPaciente: %s\\n",
                               consultas[i].paciente.nome);

                        printf("Descrição: %s\\n",
                               consultas[i].descricao);

                        achou = 1;
                    }
                }

                if (achou == 0)
                    printf("Nenhuma consulta encontrada nessa data.\\n");
                break;
            }

            case 5:
                // Não é possível listar consultas por paciente sem pacientes.
                if (totalPacientes == 0) {
                    printf("Nenhum paciente cadastrado!\\n");
                    break;
                }

                // Para cada paciente, começa a contagem em zero.
                for (int i = 0; i < totalPacientes; i++) {
                    contador[i] = 0;

                    // Conta quantas consultas pertencem ao paciente atual.
                    for (int j = 0; j < totalConsultas; j++) {
                        if (consultas[j].paciente.codigo ==
                            pacientes[i].codigo)
                            contador[i]++;
                    }
                }

                // Começa considerando o primeiro paciente como referência.
                maior = 0;

                // Exibe as contagens e encontra o maior contador.
                for (int i = 0; i < totalPacientes; i++) {
                    printf("\\nPaciente: %s\\n", pacientes[i].nome);
                    printf("Número de consultas: %d\\n", contador[i]);

                    // Guarda o índice do paciente com mais consultas.
                    if (contador[i] > contador[maior])
                        maior = i;
                }

                printf("\\nPaciente com mais atendimentos: %s\\n",
                       pacientes[maior].nome);

                printf("Total de atendimentos: %d\\n",
                       contador[maior]);
                break;

            case 0:
                printf("Programa encerrado.\\n");
                break;

            default:
                printf("Opção inválida!\\n");
        }

    } while (opcao != 0);

    return 0;
}
```

## Trechos que você precisa saber reconstruir

-   Criar estruturas que contêm outras estruturas.
-   Acessar campos aninhados, como `consultas[i].data.dia`.
-   Copiar uma estrutura para dentro de outra.
-   Fazer a busca por código.
-   Usar `achou = 0` antes da pesquisa e `achou = 1` quando encontrar.
-   Comparar dia, mês e ano usando `&&`.
-   Usar dois `for` para contar consultas de cada paciente.
-   Inicializar cada posição de `contador` antes de contar.
-   Encontrar o índice do maior contador.

## Atenção especial: estrutura dentro de estrutura

A declaração:

``` c
struct Consulta {
    struct Paciente paciente;
    struct Data data;
    char descricao[100];
};
```

significa que cada consulta contém um paciente, uma data e uma
descrição.

Exemplos de acesso: - `consultas[i].paciente.codigo` -
`consultas[i].paciente.nome` - `consultas[i].data.dia` -
`consultas[i].data.mes` - `consultas[i].data.ano` -
`consultas[i].descricao`

O ponto é usado a cada nível porque estamos acessando campos de
estruturas.

------------------------------------------------------------------------

# Revisão geral -- Conceitos que aparecem nos cinco códigos

## 1. `struct`

Uma estrutura agrupa variáveis que representam informações relacionadas.

Exemplo:

``` c
struct Produto {
    int codigo;
    char nome[50];
    float preco;
};
```

Para declarar um vetor de estruturas:

``` c
struct Produto produtos[15];
```

Para acessar um campo:

``` c
produtos[i].preco
```

## 2. Vetor e índice

Um vetor guarda vários elementos do mesmo tipo. As posições começam em
zero.

Em um vetor com dez posições, os índices válidos são de 0 até 9.

-   `i` normalmente representa a posição atual.
-   `total` normalmente representa quantos elementos foram cadastrados.
-   `vetor[total]` costuma indicar a próxima posição livre, desde que
    ainda exista capacidade.

## 3. Funções com retorno e funções `void`

Função que devolve um resultado:

``` c
float calcularMedia(float n1, float n2) {
    return (n1 + n2) / 2;
}
```

Função `void`, que não devolve um valor:

``` c
void mostrarMensagem() {
    printf("Olá!\\n");
}
```

O `return` pode devolver um valor compatível com o tipo da função. Em
uma função `int`, por exemplo, `return -1` pode indicar que uma busca
falhou.

## 4. Parâmetros e argumentos

Parâmetros são as variáveis declaradas na definição da função.
Argumentos são os valores enviados quando ela é chamada.

Na função:

``` c
float calcularMedia(float n1, float n2)
```

`n1` e `n2` são parâmetros.

Na chamada:

``` c
calcularMedia(alunos[i].nota1, alunos[i].nota2)
```

as expressões com as notas são os argumentos.

## 5. `scanf` e o operador `&`

Para ler um inteiro:

``` c
scanf("%d", &codigo);
```

Para ler um `float`:

``` c
scanf("%f", &preco);
```

O `&` fornece o endereço da variável para que `scanf` possa armazenar
nela o valor digitado.

Para ler um texto em um vetor de caracteres, como:

``` c
scanf(" %49[^\\n]", nome);
```

o nome do vetor é usado sem `&`. O espaço antes de `%` consome espaços
em branco pendentes, e a especificação lê até a quebra de linha,
limitando a entrada a 49 caracteres.

## 6. Acumulador e contador

Acumulador: guarda uma soma que cresce ao longo das repetições.

``` c
soma += valor;
```

Equivale a:

``` c
soma = soma + valor;
```

Contador: aumenta uma unidade quando determinada condição acontece.

``` c
contador++;
```

Equivale a:

``` c
contador = contador + 1;
```

## 7. Condições

-   `==`: igual.
-   `!=`: diferente.
-   `>`: maior.
-   `<`: menor.
-   `>=`: maior ou igual.
-   `<=`: menor ou igual.
-   `&&`: E -- todas as condições precisam ser verdadeiras.
-   `||`: OU -- pelo menos uma condição precisa ser verdadeira.

Exemplo:

``` c
if (qtd > 0 && qtd <= estoque) {
    // A quantidade é positiva e não ultrapassa o estoque.
}
```

## 8. Laços de repetição

### `for`

Usado quando a repetição é controlada por um contador.

``` c
for (int i = 0; i < total; i++) {
    // Processa o elemento da posição i.
}
```

### `while`

Repete enquanto a condição for verdadeira. A condição é testada antes de
executar o bloco.

### `do/while`

Executa o bloco pelo menos uma vez e testa a condição no final.

``` c
do {
    // Exibe e executa o menu.
} while (opcao != 0);
```

## 9. `switch`, `case` e `break`

O `switch` seleciona um bloco conforme o valor de uma expressão.

``` c
switch (opcao) {
    case 1:
        // Operação 1.
        break;

    case 2:
        // Operação 2.
        break;

    default:
        // Nenhuma opção reconhecida.
}
```

O `break` encerra o `case` atual. Sem ele, a execução pode continuar nos
próximos casos.

## 10. Ponteiros, `&` e `->`

Ponteiro é uma variável que guarda um endereço de memória.

``` c
struct Produto *p;
```

O operador `&` obtém o endereço de uma variável:

``` c
repor(&produtos[pos], qtd);
```

O parâmetro da função recebe esse endereço:

``` c
void repor(struct Produto *p, int qtd)
```

O operador `->` acessa um campo por meio do ponteiro:

``` c
p->quantidade += qtd;
```

É equivalente a:

``` c
(*p).quantidade += qtd;
```

A diferença importante: - `produto.campo`: acesso direto a uma
estrutura. - `ponteiro->campo`: acesso a um campo por meio de um
ponteiro.

## 11. Busca com `return -1`

Padrão que aparece em vários programas:

``` c
int buscar(struct Produto p[], int total, int codigo) {
    for (int i = 0; i < total; i++) {
        if (p[i].codigo == codigo)
            return i;
    }

    return -1;
}
```

A função devolve o índice se encontrar. Se percorrer tudo sem encontrar,
devolve `-1`.

Por isso, é comum testar:

``` c
if (pos != -1) {
    // Encontrou.
} else {
    // Não encontrou.
}
```

## 12. Maior e menor valor

Padrão para encontrar o maior valor:

``` c
if (i == 0 || vetor[i] > vetor[maior])
    maior = i;
```

O índice é guardado, não necessariamente o valor. O primeiro elemento
serve de referência inicial.

Padrão para encontrar o menor:

``` c
if (i == 0 || vetor[i] < vetor[menor])
    menor = i;
```

## 13. Laços aninhados

Um laço dentro de outro é útil quando cada elemento de uma lista precisa
ser comparado com todos os elementos de outra lista.

Exemplo do código de vendas: - O `for` externo escolhe um produto. - O
`for` interno percorre todas as vendas. - A comparação dos códigos
identifica quais vendas pertencem ao produto atual.

------------------------------------------------------------------------

# Checklist de preparação para a prova

Use esta lista para conferir se consegue reconstruir os principais
padrões sem consultar os códigos.

-   [ ] Criar uma `struct` com os campos pedidos.
-   [ ] Declarar um vetor de estruturas.
-   [ ] Acessar campos usando `vetor[i].campo`.
-   [ ] Receber dados com `scanf`.
-   [ ] Criar uma função que recebe parâmetros e devolve um resultado.
-   [ ] Diferenciar função com retorno de função `void`.
-   [ ] Criar uma função de busca que devolve o índice ou `-1`.
-   [ ] Usar `for` para percorrer os elementos cadastrados.
-   [ ] Usar `do/while` para manter um menu ativo.
-   [ ] Usar `switch/case` para separar opções.
-   [ ] Usar `break` para encerrar um caso.
-   [ ] Somar valores com acumuladores.
-   [ ] Contar ocorrências com `contador++`.
-   [ ] Encontrar o maior ou menor valor.
-   [ ] Validar código duplicado e limite do vetor.
-   [ ] Entender ponteiros, `&` e `->`.
-   [ ] Acessar estruturas aninhadas.
-   [ ] Montar dois `for` aninhados.
-   [ ] Comparar mais de uma condição com `&&` ou `||`.

# Estratégia final de estudo

Não tente decorar os cinco programas inteiros. Estude os padrões que se
repetem:

1.  **Cadastro:** receber os dados e armazenar na posição atual.
2.  **Busca:** percorrer o vetor, comparar e devolver posição ou `-1`.
3.  **Cálculo:** receber valores, processar e devolver resultado.
4.  **Atualização:** alterar um campo da estrutura, às vezes por
    ponteiro.
5.  **Relatório:** percorrer dados, acumular, contar e comparar.
6.  **Menu:** repetir as opções até escolher sair.

Quando a professora retirar um trecho, tente identificar primeiro qual
dessas tarefas aquele bloco deveria executar. Depois, reconstrua a
lógica com os comandos necessários.

**Objetivo da revisão:** conseguir explicar o propósito de cada bloco e
reconstruí-lo sem depender da memorização linha por linha.
