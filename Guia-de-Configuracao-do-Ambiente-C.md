# Guia de Configuração do Ambiente C

Esta página orienta a preparação do ambiente para compilar e executar programas em C usando o padrão C99.

---

## 1. Instalação do GCC

### Windows

No Windows, recomenda-se instalar o GCC por meio do MinGW ou MSYS2.

Opções recomendadas:

1. Instalar o Code::Blocks com MinGW incluso.
2. Instalar o MSYS2 e, dentro dele, instalar o pacote `mingw-w64`.
3. Instalar uma distribuicao MinGW e adicionar a pasta `bin` ao `PATH` do sistema.

Após a instalação, abra o terminal e teste:

```bash
gcc --version
```

Se o comando exibir a versão do compilador, o GCC está configurado corretamente.

### Linux

Em distribuições baseadas em Debian/Ubuntu:

```bash
sudo apt update
sudo apt install build-essential
gcc --version
```

### macOS

No macOS, instale as ferramentas de linha de comando:

```bash
xcode-select --install
gcc --version
```

Em muitos casos, o comando `gcc` será redirecionado para o `clang`, que também consegue compilar os programas deste trabalho.

---

## 2. Configuração do Code::Blocks

1. Abra o Code::Blocks.
2. Crie um novo projeto em `File > New > Project`.
3. Escolha `Console application`.
4. Selecione a linguagem `C`.
5. Defina o nome do projeto e a pasta.
6. Confirme se o compilador selecionado e o GNU GCC Compiler.

Para usar C99:

1. Acesse `Settings > Compiler`.
2. Na aba de opcoes do compilador, procure por opcoes adicionais.
3. Inclua:

```bash
-std=c99 -Wall -pedantic
```

Essas flags ajudam a manter o código dentro do padrão C99 e exibem avisos importantes.

---

## 3. Configuração do VS Code

1. Instale o VS Code.
2. Instale a extensao **C/C++** da Microsoft.
3. Instale e configure o GCC no sistema.
4. Abra a pasta do seu projeto no VS Code.
5. Crie uma pasta chamada `.vscode`.
6. Dentro dela, crie o arquivo `tasks.json`.

Exemplo de `tasks.json` para compilar o arquivo aberto:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Compilar C",
      "type": "shell",
      "command": "gcc",
      "args": [
        "-std=c99",
        "-Wall",
        "-pedantic",
        "${file}",
        "-o",
        "${fileDirname}/${fileBasenameNoExtension}"
      ],
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": ["$gcc"]
    }
  ]
}
```

Para executar no terminal integrado:

```bash
./nome_do_programa
```

No Windows, o executável pode ser chamado assim:

```bash
nome_do_programa.exe
```

---

## 4. Programa de Teste: Hello World

Crie um arquivo chamado `hello.c`:

```c
#include <stdio.h>

int main(void) {
    printf("Hello World!\n");
    return 0;
}
```

Compile:

```bash
gcc -std=c99 -Wall -pedantic hello.c -o hello
```

Execute:

```bash
./hello
```

No Windows:

```bash
hello.exe
```

---

## 5. Compilação Manual pelo Terminal

Para os programas do trabalho, use:

```bash
gcc -std=c99 -Wall -pedantic programa.c -o programa
```

Se houver vários arquivos `.c`, compile todos juntos:

```bash
gcc -std=c99 -Wall -pedantic main.c lista.c arquivo.c -o programa
```

Corrija todos os erros de compilação e leia os avisos gerados pelo compilador. Avisos normalmente indicam problemas que podem gerar comportamento incorreto durante a execução.
