# Formato Padrão CSV

Todos os trabalhos devem implementar persistência em arquivo CSV. Esse recurso é importante porque permite que os dados cadastrados continuem disponíveis depois que o programa for encerrado.

Em outras palavras: se o usuário cadastrar músicas, produtos, pacientes, chamadas, e-mails, senhas ou processos, essas informações devem poder ser salvas em arquivo e carregadas novamente na próxima execução.

---

## Regras Obrigatórias

- O separador obrigatório é `;` (ponto-e-vírgula).
- A primeira linha deve ser o cabeçalho com os nomes dos campos exatamente como definidos em cada tema.
- Não use espaços em branco desnecessários antes ou depois dos valores.
- Ao carregar o arquivo, a primeira linha deve ser ignorada.
- O arquivo deve ser salvo novamente sem perder registros válidos.
- O programa deve tratar arquivo inexistente na primeira execução sem encerrar de forma incorreta.

---

## Por Que Usar `;` em Vez de `,`?

Em muitos computadores configurados em português, números decimais podem usar vírgula, como `10,50`. Por isso, usar `;` como separador evita confusão entre separador de campos e separador decimal.

Exemplo:

```csv
codigo;nome;quantidade;preco
10;Mouse USB;15;49.90
```

---

## Exemplo de Leitura com `fgets` e `strtok`

Uma forma prática de ler CSV em C é usar `fgets` para ler a linha inteira e `strtok` para separar os campos.

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    FILE *arquivo = fopen("dados.csv", "r");
    char linha[256];

    if (arquivo == NULL) {
        printf("Arquivo não encontrado.\n");
        return 1;
    }

    fgets(linha, sizeof(linha), arquivo); /* ignora cabeçalho */

    while (fgets(linha, sizeof(linha), arquivo) != NULL) {
        char *campo = strtok(linha, ";");

        while (campo != NULL) {
            printf("%s\n", campo);
            campo = strtok(NULL, ";");
        }
    }

    fclose(arquivo);
    return 0;
}
```

Depois de separar os campos, você pode converter valores numéricos usando funções como `atoi` e `atof`, quando necessário.

---

## Exemplo de Leitura com `fscanf`

O `fscanf` pode ser usado quando os campos não possuem espaços internos e o formato é totalmente controlado:

```c
int id;
char titulo[50];
char artista[50];
int duracao;
char genero[30];

while (fscanf(arquivo, "%d;%49[^;];%49[^;];%d;%29[^\n]\n",
              &id, titulo, artista, &duracao, genero) == 5) {
    printf("%d - %s\n", id, titulo);
}
```

Para campos de texto com espaços, `fgets` com `strtok` costuma ser mais flexível e mais fácil de depurar.

---

## Exemplo de Escrita com `fprintf`

```c
FILE *arquivo = fopen("musicas.csv", "w");

if (arquivo == NULL) {
    printf("Erro ao abrir arquivo para escrita.\n");
    return 1;
}

fprintf(arquivo, "id;titulo;artista;duracao;genero\n");
fprintf(arquivo, "%d;%s;%s;%d;%s\n", id, titulo, artista, duracao, genero);

fclose(arquivo);
```

Ao salvar, escreva primeiro o cabeçalho e depois percorra a estrutura de dados gravando um registro por linha.

---

## Cabeçalhos Esperados por Tema

Os nomes abaixo devem ser usados exatamente como estão, pois eles indicam a ordem dos campos no arquivo.

### Trabalho A

- Tema A1: `id;titulo;artista;duracao;genero`
- Tema A2: `codigo;nome;quantidade;preco`
- Tema A3: `senha;nome;idade;gravidade`

### Trabalho B

- Tema B1: `url;titulo;dataHora`
- Tema B2: `protocolo;local;tipo;horario`
- Tema B3: `id;remetente;assunto;data`

### Trabalho C

- Tema C1: `senha;tipo;horario`
- Tema C2: `id;arquivo;paginas;tipo`
- Tema C3: `pid;nome;prioridade;tempoRestante`

---

## Cuidados Importantes

- Ao carregar, ignore a primeira linha do arquivo.
- Valide se cada linha possui todos os campos esperados.
- Não cadastre automaticamente registros duplicados ao carregar.
- Se encontrar uma linha inválida, informe o problema e continue quando possível.
- Ao sair do programa, libere a memória usada pela estrutura.
