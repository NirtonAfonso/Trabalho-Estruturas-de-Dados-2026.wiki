# Trabalho A – Listas Encadeadas Dinâmicas

## Descrição Geral

O aluno deve implementar uma lista **simplesmente encadeada** com nós alocados dinamicamente. A lista pode ser mantida ordenada ou não, conforme o tema escolhido.

Todos os nós devem ser criados com `malloc` e liberados com `free`. O programa deve ser independente dos demais trabalhos e possuir menu interativo.

---

## Temas Disponíveis

Escolha **um** dos três temas abaixo.

---

## Tema A1 – Playlist de Músicas

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador único da música |
| `titulo` | `char[50]` | Título da música |
| `artista` | `char[50]` | Nome do artista |
| `duracao` | `int` | Duração em segundos |
| `genero` | `char[30]` | Gênero musical |

### Funcionalidades específicas

- Navegação pela lista de músicas.
- Navegação bidirecional como funcionalidade extra opcional, usando lista duplamente encadeada.

### Regra obrigatória

IDs devem ser únicos.

---

## Tema A2 – Controle de Estoque

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `codigo` | `int` | Código único do produto |
| `nome` | `char[50]` | Nome do produto |
| `quantidade` | `int` | Quantidade em estoque |
| `preco` | `float` | Preço unitário |

### Funcionalidades específicas

- A lista deve ser mantida **ordenada por código** automaticamente durante a inserção.

### Regra obrigatória

O código deve ser único. Ao editar um produto, não se pode alterar o código.

---

## Tema A3 – Triagem Hospitalar

### Campos do registro

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `senha` | `int` | Senha única do paciente |
| `nome` | `char[50]` | Nome do paciente |
| `idade` | `int` | Idade do paciente |
| `gravidade` | `int` | Gravidade de 1 a 4, sendo 1 a mais grave |

### Funcionalidades específicas

- A lista deve permanecer ordenada por **gravidade** em ordem crescente.
- Em caso de empate na gravidade, a ordem deve seguir a **ordem de chegada**, usando senha crescente.

### Regra obrigatória

A senha deve ser única e a gravidade deve ser validada entre 1 e 4.

---

## Funcionalidades Obrigatórias para Todos os Temas

O programa deve implementar:

- `Inserir`: no início, no fim ou em posição específica, de acordo com a ordenação exigida pelo tema.
- `Buscar`: por campo chave (`id`, `codigo` ou `senha`), exibindo todos os dados do registro.
- `Editar`: alterar campos não chave de um registro existente.
- `Excluir`: remover um registro pela chave.
- `Listar todos`: exibir todos os registros na ordem atual da lista.
- `Salvar CSV`: gravar os dados em arquivo CSV conforme a especificação.
- `Carregar CSV`: ler o arquivo CSV ao iniciar e reconstruir a lista.
- Menu interativo com opções numéricas.

---

## Exemplo de Arquivo CSV - Tema A1

```csv
id;titulo;artista;duracao;genero
1;Bohemian Rhapsody;Queen;355;Rock
2;Blinding Lights;The Weeknd;200;Pop
```

---

## Funcionalidades Extras Sugeridas

- Lista duplamente encadeada com navegação reversa.
- Exibição de estatísticas, como total de músicas, duração média ou valor total em estoque.
- Validação rigorosa de entradas.
- Tratamento de duplicidade antes da inserção.
- Confirmação antes da exclusão de registros.

---

## Observações Importantes

- Não use vetor estático para armazenar os registros.
- Não deixe memória alocada sem liberação.
- Teste inserção, busca, edição, exclusão, salvamento e carregamento antes da entrega.
