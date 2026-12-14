# Sistema de Academia

Sistema desenvolvido em Python como projeto acadêmico da disciplina de Algoritmos, com o objetivo de gerenciar e organizar os treinos de academia.

O programa permite cadastrar exercícios, registrar a quantidade de repetições e séries, consultar treinos por data e listar os exercícios realizados em determinado mês.

### Funcionalidades

- Cadastro de treinos com data, nome do exercício, repetições e séries.
- Validação de datas e números informados pelo usuário.
- Listagem de todos os treinos cadastrados.
- Consulta detalhada dos exercícios por data.
- Listagem dos exercícios realizados por mês e ano, sem duplicações.
- Armazenamento dos registros em arquivo JSON, garantindo a persistência dos dados entre execuções.

### Tecnologias utilizadas

- Python
- Biblioteca `datetime`
- Biblioteca `json`
- Estruturas de dados: listas, dicionários e conjuntos (`set`).

### Organização do projeto

O sistema foi dividido em módulos para facilitar a organização e manutenção do código:

- `Main.py`: menu principal e integração das funcionalidades.
- `Cadastro.py`: cadastro de exercícios e validação dos dados.
- `Consultas.py`: consultas e listagem dos treinos.
- `Mensal.py`: consulta de exercícios por mês.
- `Treinos.txt`: arquivo responsável pelo armazenamento dos registros em formato JSON.

### Objetivo acadêmico

Aplicar conceitos fundamentais de lógica de programação, estruturas de dados, modularização, funções, estruturas de repetição, condicionais e manipulação de arquivos.

**Projeto acadêmico — Desenvolvido em equipe.**
