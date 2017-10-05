# 1. Comece Aqui 

## 1.1 Sobre Este Tutorial

Parte desse tutorial foi baseado no workshop [Introduction to PostGIS](http://workshops.boundlessgeo.com/postgis-intro/) da empresa [Boundless](https://boundlessgeo.com/) e está de acordo com a Licença Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional.

Esse Tutorial foi expandido para apresentar uma solução completa de implementação de um Sistema de Banco de Dados Espaciais em Sistema Gerenciador de Banco de Dados Objeto-Relacional e engloba as seguintes etapas:

1. **Modelagem Conceitual**
2. **Criação de Esquema Lógico**
3. **Implementação Física**

### 1.1.1. Instruções

As instruções são indicadas pelo tipo de notação abaixo:

Exemplo:

>Clique no botão _Next_ para continuar.

### 1.1.2. Código

Instruções em SQL ou PLPGSQL são apresentadas em uma caixa como no formato abaixo:

    SELECT postgis_full_version();

Este exemplo pode ser executado a partir de uma janela de consulta ou por meio de linhas de comando.

### 1.1.3. Notações

Notações são utilizadas para fornecer informações que são úteis, mas não são críticas para o entendimento do tópico.

Exemplo:  

    Notação:
    
    Aqui está o exemplo de uma notação que é útil, porém não é essencial ao entendimento do processo.

### 1.1.4. Funções

As funções são definidas a partir de fonte de texto em negrito.

Exemplo:

>**ST_Touches(geometry A, geometry B)** returns TRUE if either of the geometries’ boundaries intersect

### 1.1.5. Arquivos, Esquemas, Tabelas e Colunas

Nomes de Arquivos, Esquemas, Tabelas e Colunas são representados por uma caixa envoltória ao nome como no exemplo abaixo:

>Selecione o atributo `nome` na tabela `municipio`.

### 1.1.6. Menus, Submenus, Botões e Outros Elementos

Menus/submenus, botões e outros elementos de interface gráfica como campos ou check box são apresentados na formatação de texto itálico.

Exemplo:

>Clique em _Arquivo > Novo_.

>Marque a opção com a palavra _Confirma_

## 1.2 Tecnologia

Postgresql 9.1+

PostGIS 2.0+

QGIS 2.14+

# Licença
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Licença Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />Este obra está licenciado com uma Licença <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional</a>.