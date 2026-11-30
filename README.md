 Minimundo – Loja Virtual de Acessórios e Produtos Criativos

## Descrição do Projeto

Este projeto consiste em um banco de dados relacional desenvolvido para representar o funcionamento de uma loja virtual que comercializa bijuterias, chaveiros, bottons, adesivos, acessórios e presentes criativos.
O sistema tem como objetivo organizar as principais informações da loja, como clientes, produtos, categorias, pedidos, pagamentos, funcionários e estoque, permitindo o armazenamento e a consulta dos dados de maneira estruturada.
O banco de dados foi desenvolvido utilizando o MySQL, com tabelas relacionadas por meio de chaves primárias e estrangeiras, respeitando as regras de integridade dos dados.

## Estrutura do Banco de Dados

O banco de dados possui oito tabelas principais:

- **Cliente:** armazena os dados pessoais e de endereço dos clientes.
- **Categoria:** organiza os produtos de acordo com seus tipos.
- **Produto:** contém as informações dos produtos comercializados, como nome, descrição, preço e categoria.
- **Pedido:** registra os pedidos realizados pelos clientes.
- **Item_pedido:** armazena os produtos e as quantidades presentes em cada pedido.
- **Pagamento:** registra os pagamentos, incluindo valor, forma de pagamento, data e funcionário responsável.
- **Funcionário:** armazena os dados dos funcionários da loja.
- **Estoque:** controla a quantidade disponível de cada produto.

As tabelas possuem relacionamentos definidos por chaves primárias (PRIMARY KEY) e chaves estrangeiras (FOREIGN KEY), garantindo a integridade e a ligação entre as informações.

## Tecnologias e Pré-requisitos

Para executar e avaliar o projeto, são necessários:

- MySQL Server instalado e em funcionamento;
- MySQL Workbench para executar e visualizar os comandos SQL;
- Scripts SQL desenvolvidos durante as etapas do projeto.

É necessário possuir acesso ao servidor MySQL e selecionar o banco de dados correto antes de executar os comandos.

## Ordem de Execução dos Scripts

Para que o banco de dados funcione corretamente, recomenda-se seguir a ordem abaixo:

**1. Criação do banco de dados e das tabelas (CREATE TABLE)**

Executar inicialmente o script responsável pela criação do banco de dados e de suas oito tabelas, incluindo os tipos de dados, as chaves primárias, as chaves estrangeiras e as demais restrições.

**2. Inserção dos dados (INSERT)**

Após a criação das tabelas, executar os comandos INSERT para cadastrar as categorias, os clientes, os funcionários, os produtos, o estoque, os pedidos, os itens dos pedidos e os pagamentos.

A inserção deve respeitar a ordem dos relacionamentos, cadastrando primeiro os registros que serão referenciados por outras tabelas.

**3. Consultas para testes (SELECT)**

Executar os comandos SELECT para verificar os dados cadastrados e testar a recuperação de informações utilizando filtros (WHERE), ordenação (ORDER BY), limitação de resultados (LIMIT) e junções entre tabelas (JOIN).

**4. Atualização de registros (UPDATE)**

Executar os comandos UPDATE para demonstrar a alteração de informações específicas, sempre utilizando a cláusula WHERE para identificar os registros que devem ser modificados.

**5. Exclusão de registros (DELETE)**

Por último, executar os comandos DELETE para demonstrar a exclusão controlada de registros, respeitando os relacionamentos e as restrições de integridade do banco de dados.

## Considerações finais

O projeto foi desenvolvido com o objetivo de aplicar os conceitos de modelagem e banco de dados relacionais, desde a criação das tabelas até a manipulação e consulta das informações.

A estrutura permite organizar os dados da loja virtual e realizar operações de cadastro, consulta, atualização e exclusão, demonstrando na prática a utilização dos principais comandos SQL.
