# Perguntas Frequentes (FAQ)

## Preciso usar alocação dinâmica neste trabalho?

Não na versão obrigatória. Por conta do tempo disponível no semestre, a versão obrigatória do trabalho deve ser feita com vetores de `struct`.

Alocação dinâmica com `malloc`, `free` e estruturas encadeadas poderá ser usada como extra adicional.

---

## Posso usar vetor?

Sim. Nesta versão do trabalho, o uso de vetor de `struct` é a forma esperada para listas, pilhas e filas.

Exemplo:

```c
#define MAX 100

Produto produtos[MAX];
int quantidade = 0;
```

---

## Como faço uma pilha simples com vetor?

Use um vetor e uma variável `topo`.

```c
#define MAX 100

Email pilha[MAX];
int topo = -1;
```

Quando inserir, incremente o `topo`. Quando remover, use o elemento do topo e depois decremente.

---

## Como faço uma fila circular simples com vetor?

Use um vetor e controle `inicio`, `fim` e `quantidade`.

```c
#define MAX 100

Senha fila[MAX];
int inicio = 0;
int fim = 0;
int quantidade = 0;
```

Para avançar uma posição, use:

```c
fim = (fim + 1) % MAX;
```

O operador `%` faz o índice voltar para o começo quando chega ao final do vetor.

---

## É permitido usar `fflush(stdin)`?

Não é recomendado. `fflush(stdin)` não é portável em C. Prefira leituras controladas com `scanf(" %[^\n]")`, `fgets` ou uso cuidadoso de `getchar()` para tratar o buffer de entrada.

---

## Preciso entregar os três trabalhos separados?

Sim. Cada trabalho deve ser um programa independente, em arquivos `.c` separados. Se desejar, o aluno pode organizar um menu principal, mas os Trabalhos A, B e C devem poder ser avaliados separadamente.

---

## Posso criar um arquivo principal chamando os outros?

Sim. Isso pode ser considerado uma melhoria de organização. Por exemplo, você pode ter um `main.c` com um menu principal chamando funções dos trabalhos A, B e C.

Mesmo assim, cada parte precisa estar clara para avaliação.

---

## Posso criar biblioteca própria?

Sim. Separar funções em arquivos `.h` e `.c` pode ser considerado extra de organização, desde que o programa continue fácil de compilar e testar.

---

## Posso fazer interface gráfica?

Sim, como extra. A interface gráfica não substitui as funcionalidades obrigatórias. O programa ainda precisa permitir inserir, buscar, editar/remover quando o tema exigir, listar, salvar e carregar os dados.

---

## O programa precisa carregar o CSV automaticamente ao iniciar?

Sim. Cada programa deve tentar carregar o arquivo CSV correspondente ao iniciar. Se o arquivo ainda não existir, o programa deve informar a situação e continuar funcionando normalmente.

---

## O que acontece se eu escolher uma funcionalidade extra, mas uma obrigatória estiver com erro?

As funcionalidades obrigatórias têm prioridade na avaliação. Extras não compensam ausência ou falha grave em requisitos obrigatórios.

---

## Onde encontro ajuda para fazer o extra com alocação dinâmica?

Consulte a página [Orientações para Extra com Alocação Dinâmica e Encadeamento](Orientacoes-para-Extra-com-Alocacao-Dinamica-e-Encadeamento). Ela traz explicações, diagramas e pequenos trechos conceituais sem entregar o trabalho pronto.
