# 2 Criação do Banco de Dados Espaciais
**Pré-requisitos:**

PostgreSQL 9.3+

PostGIS 2.1+

## 2.1 Criação do Banco de Dados
>Abrir o programa _PGADMIN III_

>Clicar duas vezes na conexão _PostgreSQL 9.x_

>Clicar duas vezes no item _Database_

>Clicar com o botão direito sobe o item _Database_ e selecionar a opção _New Database..._

>Inserir o seguinte parâmetro:

    Name: sbde    
![](https://github.com/deamorim2/sbde/blob/master/wiki/fig01.png)
>Clicar no botão _OK_

## 2.2 Criação da Extensão Espacial

>Selecionar o banco recém-criado `sbde` e clicar no ícone do painel de comando SQL:   

>Inserir a seguinte instrução no painel de comando do PGAdmin III e clicar no botão de execução da instrução:   

    CREATE EXTENSION postgis;
