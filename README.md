# FRAMEWORK DE COLEÇÕES EM C

## 1. Apresentação

O Framework de Coleções em C é um projeto desenvolvido para a disciplina de Estrutura de Dados, com o objetivo de implementar uma biblioteca de estruturas de dados e algoritmos que permita armazenar, organizar, consultar e manipular informações de maneira eficiente.

O sistema foi desenvolvido utilizando a linguagem C e conceitos de programação genérica, alocação dinâmica de memória, estruturas de dados e modularização.

## 2. Objetivos

- Desenvolver uma coleção genérica capaz de armazenar diferentes tipos de dados.
- Implementar operações de cadastro, consulta, atualização e remoção.
- Desenvolver algoritmos de ordenação e busca.
- Implementar uma tabela hash para armazenamento e recuperação de informações.
- Implementar uma árvore binária de busca.
- Aplicar modularização e reutilização de código.
- Desenvolver um menu interativo para facilitar a utilização do framework.

## 3. Tecnologias utilizadas

- Linguagem C.
- Compilador GCC.
- Visual Studio Code.
- Terminal PowerShell.
- Padrão C11.

## 4. Estrutura do projeto

```text
FrameworkColecoes/
│
├── include/
│   ├── colecao.h
│   ├── ordenacao.h
│   ├── busca.h
│   ├── hash.h
│   └── arvore.h
│
├── src/
│   ├── colecao.c
│   ├── ordenacao.c
│   ├── busca.c
│   ├── hash.c
│   └── arvore.c
│
├── tests/
│   └── testes.c
│
├── exemplos/
│
├── main.c
└── README.md
```

## 5. Descrição dos módulos

### 5.1 Coleção genérica

O módulo de coleção permite armazenar elementos de diferentes tipos utilizando ponteiros genéricos (`void *`) e alocação dinâmica de memória.

Funcionalidades:
- Criar coleção.
- Inserir elementos.
- Consultar elementos por índice.
- Atualizar elementos.
- Remover elementos.
- Liberar memória utilizada.

### 5.2 Algoritmos de ordenação

O módulo implementa três algoritmos de ordenação:

- **Bubble Sort:** compara elementos adjacentes e realiza trocas até organizar os dados.
- **Selection Sort:** procura o menor elemento e o posiciona na posição correta.
- **Insertion Sort:** insere cada elemento na posição adequada dentro da parte já ordenada.

Os algoritmos utilizam uma função comparadora, permitindo ordenar diferentes tipos de dados.

### 5.3 Algoritmos de busca

O módulo possui dois métodos:

- **Busca Linear:** percorre os elementos sequencialmente até encontrar o valor desejado.
- **Busca Binária:** divide repetidamente o intervalo de busca pela metade. Para funcionar corretamente, a coleção precisa estar previamente ordenada pelo mesmo critério de comparação.

### 5.4 Tabela Hash

A tabela hash utiliza uma função de dispersão para localizar os elementos por meio de uma chave inteira.

O tratamento de colisões é realizado por encadeamento separado, permitindo armazenar elementos que possuem a mesma posição calculada pela função hash.

Funcionalidades:
- Criar tabela hash.
- Inserir elementos.
- Buscar elementos por chave.
- Remover elementos.
- Destruir a tabela e liberar a memória.

### 5.5 Árvore Binária de Busca

A árvore binária de busca organiza os elementos de acordo com uma função comparadora.

Os valores menores são posicionados à esquerda e os maiores à direita.

Funcionalidades:
- Criar árvore.
- Inserir elementos.
- Buscar elementos.
- Remover elementos.
- Percorrer a árvore em ordem.
- Liberar a memória utilizada.

## 6. Menu interativo

O programa possui um menu principal que permite selecionar os módulos disponíveis:

1. Gerenciar coleção (CRUD).
2. Algoritmos de ordenação.
3. Algoritmos de busca.
4. Tabela Hash.
5. Árvore Binária.
0. Encerrar programa.

O menu facilita a utilização e permite acessar as funcionalidades sem precisar modificar o código-fonte.

## 7. Compilação e execução

Para compilar o projeto utilizando o GCC, execute no terminal, dentro da pasta principal:

```powershell
gcc -Wall -Wextra -std=c11 -Iinclude src/colecao.c src/ordenacao.c src/busca.c src/hash.c src/arvore.c main.c -o menu.exe
```

Para executar:

```powershell
.\menu.exe
```

## 8. Testes realizados

Foram desenvolvidos testes para verificar o funcionamento dos módulos do framework.

Na bateria de testes automatizados realizada, foram obtidos os seguintes resultados:

- Total de testes: 43.
- Testes aprovados: 43.
- Testes com erro: 0.

Todos os testes automatizados executados foram aprovados.

Também foi realizado um teste manual do menu interativo, incluindo cadastro e listagem de produtos, retorno ao menu principal e encerramento do programa.

## 9. Gerenciamento de memória

O projeto utiliza alocação dinâmica de memória por meio das funções `malloc`, `realloc` e `free`.

Esses recursos permitem que as estruturas sejam criadas conforme a necessidade do programa, evitando limitar o armazenamento a uma quantidade fixa de elementos.

A liberação da memória é realizada por funções específicas de destruição das estruturas.

## 10. Conclusão

O desenvolvimento do Framework de Coleções em C permitiu aplicar na prática conceitos fundamentais de Estrutura de Dados e programação em linguagem C.

A implementação dos módulos de coleção genérica, ordenação, busca, tabela hash e árvore binária possibilitou compreender diferentes formas de organização e manipulação de informações.

O projeto também demonstrou a importância da modularização, reutilização de código, alocação dinâmica de memória e realização de testes para verificar a confiabilidade de um software.

Conclui-se que os objetivos propostos foram alcançados nos módulos implementados e testados, resultando em um framework modular com menu interativo e funcionalidades reutilizáveis.