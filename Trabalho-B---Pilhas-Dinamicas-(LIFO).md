# Trabalho B – Pilhas Dinâmicas (LIFO)

## Descrição Geral

O aluno deve implementar uma **pilha dinâmica** encadeada com operações de empilhar (`push`) e desempilhar (`pop`). Todos os nós devem ser alocados com `malloc` e liberados com `free`.

A pilha segue o princípio **LIFO**: o último elemento inserido é o primeiro a ser removido.

---

## Temas Disponíveis

Escolha **um** dos três temas abaixo.

---

## Tema B1 – Histórico de Navegação Web

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `url` | `char[100]` | Endereco da pagina |
| `titulo` | `char[50]` | Titulo da pagina |
| `dataHora` | `char[20]` | Data e hora da visita |

### Funcionalidades específicas

Este tema deve usar duas pilhas:

- `historico`: páginas visitadas.
- `futuro`: páginas disponíveis para avançar.

### Operações específicas

- Visitar nova página: fazer `push` na pilha `historico` e limpar a pilha `futuro`.
- Voltar: fazer `pop` da pilha `historico` e `push` na pilha `futuro`.
- Avancar: fazer `pop` da pilha `futuro` e `push` na pilha `historico`.

---

## Tema B2 – Chamadas de Emergência

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `protocolo` | `int` | Número único da chamada |
| `local` | `char[50]` | Local da emergência |
| `tipo` | `char[30]` | Tipo da ocorrência |
| `horario` | `char[20]` | Horario da chamada |

### Funcionalidades específicas

- Pilha unica.
- Atender chamada significa desempilhar (`pop`) e exibir os dados da chamada atendida.

### Operações específicas

- Registrar chamada (`push`).
- Atender ultima chamada (`pop`).
- Consultar ultima chamada sem atender (`peek`).

---

## Tema B3 – Bandeja de E-mails Não Lidos

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador único do e-mail |
| `remetente` | `char[50]` | Remetente |
| `assunto` | `char[100]` | Assunto do e-mail |
| `data` | `char[20]` | Data de recebimento |

### Funcionalidades específicas

- Pilha unica.
- O último e-mail recebido deve ser o primeiro a ser lido.

### Operações específicas

- Receber e-mail (`push`).
- Ler e-mail (`pop`).
- Marcar como lido, removendo um e-mail específico do meio da pilha com uso de uma pilha auxiliar.

---

## Funcionalidades Obrigatórias

O programa deve implementar:

- `Push`: inserir elemento no topo da pilha.
- `Pop`: remover e retornar ou processar o elemento do topo.
- `Peek`: consultar o topo sem remover.
- `Listar`: mostrar todos os elementos da pilha, do topo para a base.
- `Salvar CSV`: gravar os dados atuais em arquivo.
- `Carregar CSV`: reconstruir a pilha a partir do arquivo.
- Menu interativo.

---

## Exemplo de Arquivo CSV - Tema B2

```csv
protocolo;local;tipo;horario
1001;Av. Paulista;Acidente;14:30
1002;Rua das Flores;Incendio;14:35
```

---

## Funcionalidades Extras Sugeridas

- Interface colorida no terminal.
- Limpeza completa de memória ao sair.
- Relatorio de total de chamadas atendidas.
- Contagem de elementos atualmente na pilha.
- Confirmacao antes de limpar pilhas inteiras.

---

## Observações Importantes

- A pilha deve ser encadeada, nao baseada em vetor.
- Ao remover elementos, libere os nos com `free`.
- No carregamento CSV, preserve a ordem correta da pilha.
