# Formato Padrão CSV

Todos os trabalhos devem implementar persistencia em arquivo CSV.

---

## Regras Obrigatórias

- O separador obrigatório é `;` (ponto-e-vírgula).
- A primeira linha deve ser o cabeçalho com os nomes dos campos exatamente como definidos em cada tema.
- Não use espaços em branco desnecessários antes ou depois dos valores.
- Ao carregar o arquivo, a primeira linha deve ser ignorada.
- O arquivo deve ser salvo novamente sem perder registros validos.
- O programa deve tratar arquivo inexistente na primeira execução sem encerrar de forma incorreta.

---

## Exemplo de Leitura com `fgets` e `strtok`

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    FILE *arquivo = fopen("dados.csv", "r");
    char linha[256];

    if (arquivo == NULL) {
        printf("Arquivo nao encontrado.\n");
        return 1;
    }

    fgets(linha, sizeof(linha), arquivo); /* ignora cabecalho */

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

---

## Exemplo de Leitura com `fscanf`

O `fscanf` pode ser usado quando os campos nao possuem espacos internos e o formato e totalmente controlado:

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

Para campos de texto com espacos, `fgets` com `strtok` costuma ser mais flexivel.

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

---

## Cabecalhos Esperados por Tema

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
