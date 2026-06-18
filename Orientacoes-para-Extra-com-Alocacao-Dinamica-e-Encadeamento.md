# Orientações para Extra com Alocação Dinâmica e Encadeamento

Esta página é um guia para quem quiser tentar o extra com alocação dinâmica e estruturas encadeadas.

Atenção: esta página **não entrega o trabalho pronto**. Ela apresenta ideias, diagramas e pequenos trechos de apoio para ajudar você a entender o caminho.

Na versão obrigatória do trabalho, use vetores de `struct`. A implementação com `malloc`, `free`, nós e ponteiros é opcional e pode acrescentar até mais 1,0 ponto, além dos extras gerais.

---

## O Que Muda em Relação ao Vetor?

Com vetor, os registros ficam em posições fixas:

```c
Registro lista[MAX];
int quantidade = 0;
```

Com estrutura encadeada, cada registro fica dentro de um nó, e cada nó aponta para o próximo.

![Lista encadeada](assets/lista-encadeada.svg)

```mermaid
flowchart LR
    A["Vetor de struct<br/>posição 0"] --> B["posição 1"]
    B --> C["posição 2"]

    D["Lista encadeada<br/>No 1"] --> E["No 2"]
    E --> F["No 3"]
    F --> G["NULL"]
```

No vetor, você acessa pelo índice. Na lista encadeada, você percorre de nó em nó.

---

## O Que É um Nó?

Um nó é uma `struct` que guarda:

- os dados do registro;
- um ponteiro para o próximo nó.

Exemplo conceitual:

```c
typedef struct No {
    Registro dado;
    struct No *proximo;
} No;
```

Esse exemplo não resolve nenhum tema sozinho. Ele apenas mostra a ideia: cada nó carrega um registro e sabe onde está o próximo.

---

## O Que É Alocação Dinâmica?

Alocação dinâmica é pedir memória durante a execução do programa. Em C, isso normalmente é feito com `malloc`.

Exemplo conceitual:

```c
No *novo = malloc(sizeof(No));

if (novo == NULL) {
    printf("Erro ao alocar memória.\n");
}
```

Quando você não precisar mais daquele nó, deve liberar a memória com `free`.

![Fluxo malloc free](assets/malloc-free.svg)

```mermaid
flowchart TD
    A["Preciso de um novo nó"] --> B["malloc(sizeof(No))"]
    B --> C{"Deu certo?"}
    C -->|Sim| D["Preencher dados"]
    C -->|Não| E["Mostrar erro"]
    D --> F["Usar na estrutura"]
    F --> G["Remover quando necessário"]
    G --> H["free(no)"]
```

---

## Lista Encadeada

Na lista encadeada, você guarda um ponteiro para o primeiro nó.

```c
No *inicio = NULL;
```

Inserir no início, em ideia geral:

```c
novo->proximo = inicio;
inicio = novo;
```

Para buscar um elemento, você percorre:

```c
No *atual = inicio;

while (atual != NULL) {
    /* verificar atual->dado */
    atual = atual->proximo;
}
```

![Lista encadeada](assets/lista-encadeada.svg)

---

## Pilha Encadeada

Na pilha encadeada, o topo aponta para o nó mais recente.

![Pilha encadeada](assets/pilha-encadeada.svg)

```mermaid
flowchart TD
    A["topo"] --> B["No 3"]
    B --> C["No 2"]
    C --> D["No 1"]
    D --> E["NULL"]
```

Ideia de `push`:

```c
novo->proximo = topo;
topo = novo;
```

Ideia de `pop`:

```c
No *remover = topo;
topo = topo->proximo;
free(remover);
```

Antes de remover, sempre verifique se `topo != NULL`.

---

## Fila Encadeada

Na fila encadeada, normalmente usamos dois ponteiros:

```c
No *inicio = NULL;
No *fim = NULL;
```

O `inicio` aponta para quem será atendido primeiro. O `fim` aponta para onde o próximo elemento será inserido.

![Fila encadeada](assets/fila-encadeada.svg)

```mermaid
flowchart LR
    I["inicio"] --> A["No 1"]
    A --> B["No 2"]
    B --> C["No 3"]
    F["fim"] --> C
    C --> N["NULL"]
```

Ao enfileirar, o novo nó entra no fim. Ao desenfileirar, o nó removido sai do início.

---

## Fila Circular Encadeada

A fila circular encadeada é um desafio opcional mais avançado. Nela, o último nó aponta novamente para o primeiro.

```mermaid
flowchart LR
    A["No 1"] --> B["No 2"]
    B --> C["No 3"]
    C --> A
    F["fim"] --> C
```

Ela exige mais cuidado, principalmente quando a fila está vazia ou possui apenas um elemento.

Para o trabalho obrigatório, a fila circular deve ser feita com vetor. A versão encadeada é apenas para quem quiser tentar o extra.

---

## Cuidados ao Remover um Nó

Remover nós é uma das partes que mais exige atenção. Existem três situações comuns:

```mermaid
flowchart TD
    A["Remover nó"] --> B["Está no início?"]
    A --> C["Está no meio?"]
    A --> D["Está no fim?"]
    B --> E["Atualizar ponteiro inicio"]
    C --> F["Ligar anterior ao próximo"]
    D --> G["Atualizar ponteiro fim, se existir"]
    E --> H["free(no removido)"]
    F --> H
    G --> H
```

Pense sempre nestas perguntas:

- Quem apontava para o nó removido?
- Para onde esse ponteiro deve apontar agora?
- O nó removido foi liberado com `free`?
- A estrutura ficou vazia?

---

## O Que Conta Para o Extra?

Para o extra com alocação dinâmica e encadeamento, será observado se você:

- usou `malloc` para criar nós;
- usou `free` para liberar nós removidos;
- organizou as estruturas com ponteiros;
- tratou corretamente estrutura vazia;
- manteve todas as funcionalidades obrigatórias;
- conseguiu explicar sua implementação.

Não basta usar `malloc` em uma função isolada. O uso de alocação dinâmica e encadeamento precisa fazer sentido na estrutura escolhida.

---

## Dica Final

Se você quiser tentar o extra, comece por uma estrutura pequena antes de adaptar o tema completo.

Uma boa ordem é:

1. criar uma lista encadeada mínima;
2. inserir três registros simples;
3. listar os registros;
4. remover um registro;
5. liberar toda a memória;
6. só depois adaptar para o tema escolhido.
