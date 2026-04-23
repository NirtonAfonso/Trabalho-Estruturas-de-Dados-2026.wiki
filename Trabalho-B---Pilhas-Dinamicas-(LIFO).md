# Trabalho B – Pilhas Dinâmicas (LIFO)

## Visão Geral

Neste trabalho, você deverá implementar uma **pilha dinâmica encadeada** em linguagem C. A pilha é uma estrutura em que o último elemento inserido é o primeiro a sair. Esse comportamento é conhecido como **LIFO**, do inglês *Last In, First Out*.

Todos os elementos da pilha devem ser nós alocados dinamicamente com `malloc` e liberados com `free`. Não é permitido implementar a pilha usando vetor.

O objetivo principal é praticar:

- inserção no topo da pilha (`push`);
- remoção do topo (`pop`);
- consulta do topo sem remover (`peek`);
- listagem do topo até a base;
- manipulação de uma ou mais pilhas;
- salvamento e carregamento em arquivo CSV.

---

## Antes de Escolher o Tema

Todos os temas trabalham com pilha, mas cada um tem uma proposta diferente.

- Se você quer um tema mais visual e parecido com ações de navegador, escolha **B1 - Histórico de Navegação Web**.
- Se você quer um tema mais direto, com uma pilha única e operações bem clássicas, escolha **B2 - Chamadas de Emergência**.
- Se você quer praticar remoção de item do meio usando pilha auxiliar, escolha **B3 - Bandeja de E-mails Não Lidos**.

O mais importante é conseguir demonstrar que a lógica LIFO está sendo respeitada.

---

## Tema B1 – Histórico de Navegação Web

### Ideia do Tema

Você irá simular o funcionamento básico dos botões de voltar e avançar de um navegador. Para isso, o programa deverá usar duas pilhas:

- uma pilha para o histórico de páginas visitadas;
- uma pilha para as páginas disponíveis para avançar.

Este tema é interessante porque mostra como pilhas podem ser usadas em situações reais, como desfazer/refazer ações ou navegar entre estados.

### Campos do Registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `url` | `char[100]` | Endereço da página |
| `titulo` | `char[50]` | Título da página |
| `dataHora` | `char[20]` | Data e hora da visita |

### Regras Específicas

- Ao visitar uma nova página, ela deve ser empilhada em `historico`.
- Ao visitar uma nova página, a pilha `futuro` deve ser limpa.
- Ao voltar, uma página deve sair de `historico` e ir para `futuro`.
- Ao avançar, uma página deve sair de `futuro` e voltar para `historico`.
- O programa deve tratar o caso em que não há página para voltar ou avançar.

### Exemplo de Fluxo

```text
Visitar A
Visitar B
Visitar C
Voltar  -> C sai do histórico e vai para futuro
Voltar  -> B sai do histórico e vai para futuro
Avançar -> B sai de futuro e volta para histórico
```

---

## Tema B2 – Chamadas de Emergência

### Ideia do Tema

Você irá simular uma pilha de chamadas de emergência. A última chamada registrada será a primeira chamada atendida.

Este é o tema mais próximo da pilha clássica: inserir no topo, remover do topo e consultar o topo.

### Campos do Registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `protocolo` | `int` | Número único da chamada |
| `local` | `char[50]` | Local da emergência |
| `tipo` | `char[30]` | Tipo da ocorrência |
| `horario` | `char[20]` | Horário da chamada |

### Regras Específicas

- A pilha é única.
- Registrar chamada significa fazer `push`.
- Atender chamada significa fazer `pop`.
- Consultar última chamada significa fazer `peek`.
- O protocolo deve ser único.

### Exemplo de Fluxo

```text
Registrar protocolo 1001
Registrar protocolo 1002
Consultar topo -> protocolo 1002
Atender        -> remove protocolo 1002
Atender        -> remove protocolo 1001
```

---

## Tema B3 – Bandeja de E-mails Não Lidos

### Ideia do Tema

Você irá simular uma bandeja de e-mails não lidos. O último e-mail recebido fica no topo da pilha e, por isso, será o primeiro a ser lido.

Este tema tem um desafio extra: remover um e-mail específico que pode estar no meio da pilha. Para isso, você deverá usar uma pilha auxiliar.

### Campos do Registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador único do e-mail |
| `remetente` | `char[50]` | Remetente |
| `assunto` | `char[100]` | Assunto do e-mail |
| `data` | `char[20]` | Data de recebimento |

### Regras Específicas

- Receber e-mail significa fazer `push`.
- Ler e-mail significa fazer `pop`.
- Marcar como lido deve remover um e-mail específico.
- Para remover um item do meio, use uma pilha auxiliar para guardar temporariamente os elementos acima dele.
- O `id` deve ser único.

### Exemplo de Remoção com Pilha Auxiliar

Imagine que a pilha esteja assim:

```text
Topo -> Email 3
        Email 2
Base -> Email 1
```

Se o usuário quiser marcar o Email 2 como lido:

1. remova o Email 3 e coloque na pilha auxiliar;
2. encontre e remova o Email 2;
3. devolva o Email 3 para a pilha principal.

---

## Funcionalidades Obrigatórias

O programa deve implementar:

- `Push`: inserir elemento no topo da pilha.
- `Pop`: remover e retornar ou processar o elemento do topo.
- `Peek`: consultar o topo sem remover.
- `Listar`: mostrar todos os elementos da pilha, do topo para a base.
- `Salvar CSV`: gravar os dados atuais em arquivo.
- `Carregar CSV`: reconstruir a pilha a partir do arquivo.
- Menu interativo com opções numéricas.
- Liberação completa da memória antes de sair.

---

## Roteiro Sugerido de Implementação

1. Defina a `struct` do registro e a `struct` do nó.
2. Crie a função `push`.
3. Crie a função `pop`.
4. Crie a função `peek`.
5. Crie a função de listagem.
6. Implemente o menu.
7. Adicione validações para pilha vazia.
8. Implemente salvar em CSV.
9. Implemente carregar do CSV preservando a ordem correta.
10. Teste operações repetidas de empilhar e desempilhar.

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
- Relatório de total de chamadas atendidas, páginas visitadas ou e-mails lidos.
- Contagem de elementos atualmente na pilha.
- Confirmação antes de limpar pilhas inteiras.
- Exportação de relatório simples em `.txt`.

---

## Observações Importantes

- A pilha deve ser encadeada, não baseada em vetor.
- Ao remover elementos, libere os nós com `free`.
- Trate pilha vazia antes de `pop` e `peek`.
- No carregamento CSV, preserve a ordem correta da pilha.
- Evite duplicidade nos campos de identificação quando o tema exigir.
