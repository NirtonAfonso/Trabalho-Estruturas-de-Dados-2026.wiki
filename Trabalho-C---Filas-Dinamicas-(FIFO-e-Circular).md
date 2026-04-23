# Trabalho C – Filas Dinâmicas (FIFO e Circular)

## Descrição Geral

O aluno deve implementar **duas filas** totalmente dinâmicas:

- **Fila simples:** encadeada, com ponteiros `inicio` e `fim`.
- **Fila circular:** encadeada em anel, em que o último nó aponta para o primeiro e um ponteiro `fim` aponta para o último elemento.

Todos os nós devem ser alocados com `malloc` e liberados com `free`.

---

## Temas Disponíveis

Escolha **um** dos três temas abaixo.

---

## Tema C1 – Atendimento Bancário

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `senha` | `int` | Senha de atendimento |
| `tipo` | `char` | `N` para normal ou `P` para preferencial |
| `horario` | `char[20]` | Horario de chegada |

### Estruturas

- Fila normal dinamica simples para senhas normais.
- Fila preferencial circular encadeada para senhas preferenciais.

### Regra de atendimento

Chamar 2 senhas normais para cada 1 senha preferencial, ou implementar uma regra configuravel.

### Operações

- Gerar senha e enfileirar na fila correta.
- Chamar proximo obedecendo a regra de prioridade.
- Exibir filas.
- Buscar senha.
- Cancelar senha.

---

## Tema C2 – Fila de Impressão

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador do trabalho de impressão |
| `arquivo` | `char[50]` | Nome do arquivo |
| `paginas` | `int` | Quantidade de paginas |
| `tipo` | `char` | `N` para normal ou `P` para prioritario |

### Estruturas

- Fila normal dinamica.
- Fila prioritaria circular encadeada.

### Regra de atendimento

Atender sempre um trabalho prioritario se existir. Se nao houver prioritario, atender um trabalho normal.

### Operações

- Enfileirar trabalho.
- Processar proximo, exibindo detalhes e removendo da fila.
- Listar ambas as filas.
- Cancelar trabalho.

---

## Tema C3 – Escalonador de Processos (Round-Robin)

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `pid` | `int` | Identificador do processo |
| `nome` | `char[30]` | Nome do processo |
| `prioridade` | `int` | Prioridade do processo |
| `tempoRestante` | `int` | Tempo restante de execução |

### Estrutura

- Fila circular encadeada unica.

### Funcionamento

O escalonador percorre a fila circular, executando cada processo por um quantum fixo, por exemplo, 2 unidades de tempo. Apos o quantum, se o processo ainda tiver tempo restante, ele volta ao fim da fila. Se terminar, ele e removido.

### Operacoes

- Adicionar processo.
- Executar proximo e simular o quantum.
- Listar fila de prontos.
- Remover processo, simulando matar o processo.

---

## Funcionalidades Obrigatórias

O programa deve implementar:

- `Enfileirar`: inserir no fim.
- `Desenfileirar`: remover do início ou atender.
- `Consultar próximo`: espiar o início sem remover.
- `Listar`: exibir toda a fila.
- `Salvar CSV`: gravar os dados atuais em arquivo.
- `Carregar CSV`: reconstruir a fila a partir do arquivo.
- Menu interativo.

---

## Exemplo de Arquivo CSV - Tema C1

```csv
senha;tipo;horario
1;N;09:05
2;P;09:06
3;N;09:07
```

---

## Funcionalidades Extras Sugeridas

- Estatísticas de atendimento, como total atendido e tempo médio de espera.
- Salvar o estado das duas filas em arquivos separados.
- Salvar o estado das duas filas em uma unica secao estruturada.
- Configuração da proporção de prioridade no menu.
- Confirmacao antes de cancelar senhas ou trabalhos.

---

## Observações Importantes

- A fila circular deve ser encadeada, não baseada em vetor.
- O último nó da fila circular deve apontar para o primeiro.
- Ao remover elementos, atualize corretamente os ponteiros `inicio`, `fim` e os enlaces circulares.
