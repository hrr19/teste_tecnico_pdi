# Desafio Técnico — Pentaho (PDI) + MySQL

Este repositório contém a implementação do ETL solicitado nas questões 8, 9 e 10 do desafio, utilizando **Pentaho Data Integration (PDI / Spoon)** e **MySQL**.

## Estrutura do projeto

* `pdi/`

  * Transformações (`.ktr`) para carga das dimensões e fatos
  * Job principal (`.kjb`) que orquestra a execução das transformações
* `sql/`

  * `create_tables.sql`: script para criação das tabelas do modelo dimensional no MySQL

## Pré-requisitos

* Java (JDK/JRE) instalado e configurado
* Pentaho Data Integration (Spoon)
* MySQL (local) + cliente (ex: DBeaver)
* Driver MySQL (JAR) configurado no PDI
* Dataset `DATASET_TESTE_DE.csv` disponível localmente (não incluído no repositório)

## Banco de dados

1. Crie o schema e as tabelas executando:

   * `sql/create_tables.sql`

2. Configure no PDI a conexão com o MySQL

   * Host: `localhost`
   * Port: `3306`
   * Database: `INVOLVES_DW`

## Execução do ETL

1. Abra o Spoon
2. Abra o Job principal em `pdi/` (arquivo `.kjb`)
3. Ajuste o caminho do CSV nos steps de input (se necessário)
4. Execute o job para carregar as dimensões e fatos


