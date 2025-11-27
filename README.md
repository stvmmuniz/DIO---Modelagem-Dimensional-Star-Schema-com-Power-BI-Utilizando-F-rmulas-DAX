# Desafio de Projeto: Modelagem Dimensional (*Star Schema*) com Power BI Utilizando Fórmulas DAX

## Introdução:
Este projeto apresenta a modelagem de um banco de dados dimensional tipo *star schema* e foi desenvolvido para atender ao **Desafio de Projeto: Modelagem Dimensional Star Schema com Power BI Utilizando Fórmulas DAX**, que integra o Bootcamp Klabin – Excel e Power BI Dashboards na DIO.

## Objetivo:

Realizar a modelagem de um banco de dados dimensional tipo *star_schema* com foco na análise das métricas relacionadas as vendas.

## Requisitos:

-   Utilizar modelo **star_schema**;
-   Utilizar a base de dados **Financial Sample** do Power BI;
-   Criar a tabela fato com foco na análise de dados das vendas;
-   Criar as tabelas dimensão;
-   Criar uma tabela dimensão de datas utilizando funções DAX.

## Processo de Modelagem dos Dados:

O processo de modelagem de dados iniciou com a importação da base **`Financial Sample`**. Na sequência esta base de dados foi duplicada e renomeada para **`financials_origem`** e mantida oculta apenas como backup para a preservação dos dados originais.

Em seguida iniciou-se o processo de análise da base de dados com objetivo de separar os dados relacionados a Fatos e as Dimensões, observando-se as orientações apresentadas durante curso, uma vez que base de dados é limitada quanto aos atributos descritivos (Dimensões).

Após a análise dos dados foram criadas as seguintes tabelas:

### Tabela Fato: `F_Vendas`
*Contém as métricas relacionadas as **vendas**, objeto de análise desta modelagem dimensional.*

*Nesta tabela também estão as as chaves estrangeiras (FK) que farão o relacionamento com as Surrogate Key (SK) das tabelas dimensões.*

### Tabelas Dimensões:

### `D_Produtos`  `D_Produtos_Detalhes`
*Contém as informações especificas e detalhadas de cada produto.*

### `D_Detalhes`  `D_Descontos`
*Contém as informações detalhadas referente as vendas e aos descontos aplicados.*

### `D_Data`
*Contém a dimensão *Tempo* e foi criada para permitir análises temporais.*

## Recursos Utilizados no Processo de Modelagem dos Dados:

- [X] **Agrupamento:** *Utilizado na tabela `D_Produtos` para criar os dados estatísticos e consolidados por produto;*

- [X] **Adicionar Coluna Condicional:** *Utilizado na tabela `D_Descontos` e `D_Produtos_Detalhes` para criar e popular os dados da coluna `ID_Produto` permitindo a referência com a tabela `D_Produtos`;*

- [X] **Adicionar Coluna Índice:** *Utilizado para criar as Surrogate Keys (SK) em todas as tabelas;

- [X] **Funções DAX `CALENDARAUTO`, `FORMAT`, `YEAR`, `MONTH`e `WEEKNU`:** *Utilizado para criar a tabela `D_Data` e suas colunas `Date`, `Dia_Semana`, `Ano`, `Mês_Número`, `Semana_Número`.*


## Modelo Dimensional (*Star Schema*)

![Minha imagem](stvmmuniz_desafio_star_schema_dax_financials.jpg)


<br>

## Arquivos:

- [X] Projeto Modelagem Dimensional (formato .pbix): [Clique aqui para visualizar o arquivo.](stvmmuniz_desafio_star_schema_dax_financials_ver00.pbix)
 

     
<br><br>
**Escrito por:** *stvmmuniz*
