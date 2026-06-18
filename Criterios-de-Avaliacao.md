# Critérios de Avaliação

Esta página apresenta a referência de avaliação do trabalho prático. O trabalho valerá até **6,0 pontos**. O restante da nota da disciplina será composto por atividades estruturadas.

Os critérios podem ser ajustados ao longo do semestre, de acordo com o andamento da turma, os conteúdos trabalhados em aula e os combinados feitos com o professor.

---

## Barema Inicial do Trabalho Prático

| Critério | Pontuação Máxima |
|----------|------------------|
| Funcionalidades obrigatórias funcionando corretamente | 2,5 |
| Persistência em arquivo CSV: salvar, carregar e reconstruir os dados sem erros | 1,0 |
| Interface e usabilidade: menus claros, mensagens compreensíveis e tratamento de entradas inválidas | 0,8 |
| Organização do código: indentação, nomes coerentes, funções bem separadas e comentários úteis | 0,7 |
| Relatório simples: explicação das escolhas, dificuldades e decisões de implementação | 1,0 |
| **Total do Trabalho Prático** | **6,0** |

---

## Extras

Os extras só devem ser implementados depois que as funcionalidades obrigatórias estiverem funcionando bem. Eles não substituem requisitos básicos.

### Extras gerais - até 1,0 ponto

Podem ser considerados extras gerais:

- personalização do terminal com cores, telas e mensagens mais amigáveis;
- interface gráfica;
- biblioteca própria com arquivos `.h` e `.c`;
- arquivo principal integrador, como um `main.c`, chamando os outros módulos;
- relatórios e estatísticas;
- validações adicionais;
- melhorias específicas sugeridas nas páginas de cada tema.

### Extra adicional com alocação dinâmica e encadeamento - até mais 1,0 ponto

Quem fizer o trabalho usando alocação dinâmica e estruturas encadeadas poderá receber até mais 1,0 ponto, desde que:

- use `malloc` e `free` corretamente;
- implemente nós e ponteiros de forma consistente;
- libere a memória usada;
- mantenha todas as funcionalidades obrigatórias;
- consiga explicar a implementação.

Esse extra é adicional aos extras gerais. Portanto, o total máximo de extras pode chegar a **2,0 pontos**.

---

## O Que Será Observado na Prática

Além de executar o programa, a avaliação deve observar se o aluno aplicou corretamente os conceitos esperados para a versão escolhida.

Na versão obrigatória com vetores, serão observados:

- uso correto de `struct`;
- controle adequado de `quantidade`, `topo`, `inicio` e `fim`;
- tratamento de estrutura cheia e estrutura vazia;
- validação de chaves duplicadas quando o tema exigir;
- remoção sem deixar dados inconsistentes;
- salvamento e carregamento em CSV;
- código compreensível para leitura e manutenção.

Na versão extra com encadeamento, também serão observados:

- criação correta dos nós;
- atualização correta dos ponteiros;
- liberação da memória;
- tratamento de ponteiro `NULL`;
- ausência de vazamento de memória evidente.

---

## Sobre a Nota Final

A tendência é que a nota do trabalho prático considere os três programas:

1. Trabalho A - Listas Simples.
2. Trabalho B - Pilhas Simples.
3. Trabalho C - Filas Simples.

A forma exata de composição da nota será analisada com o tempo e confirmada em sala.

---

## Sobre Prazos

A data de entrega ainda será ajustada futuramente. O prazo final será definido de acordo com o calendário da disciplina, o andamento das aulas e o tempo necessário para que todos consigam desenvolver, testar e revisar os programas com qualidade.
