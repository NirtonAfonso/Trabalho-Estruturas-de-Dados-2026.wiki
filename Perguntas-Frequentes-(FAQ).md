# Perguntas Frequentes (FAQ)

## Posso usar vetor estático para a fila circular?

Não. Todas as estruturas devem ser dinâmicas, com nós alocados usando `malloc`. A fila circular deve ser implementada como lista encadeada circular.

---

## Como tratar `malloc` retornando `NULL`?

O programa deve exibir uma mensagem de erro clara e encerrar a operação com segurança. Em situações simples, pode encerrar o programa; em implementações mais robustas, pode tentar recuperar e voltar ao menu.

---

## É permitido usar `fflush(stdin)`?

Não. `fflush(stdin)` não é portável em C. Prefira leituras controladas com `scanf(" %[^\n]")`, `fgets` ou uso cuidadoso de `getchar()` para tratar o buffer de entrada.

---

## Como evitar vazamento de memoria?

Todo nó alocado deve ser liberado com `free`. Isso deve ocorrer especialmente ao remover elementos, reinicializar estruturas, limpar pilhas/filas/listas e antes de encerrar o programa.

---

## Preciso entregar os três trabalhos separados?

Sim. Cada trabalho deve ser um programa independente, em arquivos `.c` separados. Se desejar, o aluno pode organizar um menu principal, mas os Trabalhos A, B e C devem poder ser avaliados separadamente.

---

## Posso usar bibliotecas prontas de listas, pilhas ou filas?

Não. O objetivo do trabalho é implementar manualmente as estruturas dinâmicas usando ponteiros, `struct`, `malloc` e `free`.

---

## O programa precisa carregar o CSV automaticamente ao iniciar?

Sim. Cada programa deve tentar carregar o arquivo CSV correspondente ao iniciar. Se o arquivo ainda não existir, o programa deve informar a situação e continuar funcionando normalmente.

---

## O que acontece se eu escolher uma funcionalidade extra, mas uma obrigatoria estiver com erro?

As funcionalidades obrigatórias têm prioridade na avaliação. Extras não compensam ausência ou falha grave em requisitos obrigatórios.
