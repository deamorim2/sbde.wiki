# 3 Implementação de Classes Georreferenciadas

## 3.1 Análise dos Dados de Entrada

### 3.1.1 Resumo:

Os dados de entrada compreendem os sistemas de arquivos com dados georreferenciados no formato shapefile das Terras Indígenas do Brasil (LIM_Terra_Indigena_A.shp) a partir da Base Cartográfica Contínua do Brasil 1:250.000 (2015)

[ftp://geoftp.ibge.gov.br/cartas_e_mapas/bases_cartograficas_continuas/bc250/versao2015/](ftp://geoftp.ibge.gov.br/cartas_e_mapas/bases_cartograficas_continuas/bc250/versao2015/) 

**Terras Indígenas Tradicionalmente Ocupadas**

De acordo com a Constituição Federal vigente, os povos indígenas detêm o direito originário e o usufruto exclusivo sobre as terras que tradicionalmente ocupam.

**Fases do procedimento demarcatório das terras tradicionalmente ocupadas**

As fases do procedimento demarcatório das terras tradicionalmente ocupadas, abaixo descritas, são definidas por Decreto da Presidência da República e atualmente consistem em:

•	Em estudo: Realização dos estudos antropológicos, históricos, fundiários, cartográficos e ambientais, que fundamentam a identificação e a delimitação da terra indígena.

•	Delimitadas: Terras que tiveram os estudos aprovados pela Presidência da Funai, com a sua conclusão publicada no Diário Oficial da União e do Estado, e que se encontram na fase do contraditório administrativo ou em análise pelo Ministério da Justiça, para decisão acerca da expedição de Portaria Declaratória da posse tradicional indígena.
•	Declaradas: Terras que obtiveram a expedição da Portaria Declaratória pelo Ministro da Justiça e estão autorizadas para serem demarcadas fisicamente, com a materialização dos marcos e georreferenciamento.

•	Homologadas: Terras que possuem os seus limites materializados e georreferenciados, cuja demarcação administrativa foi homologada por decreto Presidencial.

•	Regularizadas: Terras que, após o decreto de homologação, foram registradas em Cartório em nome da União e na Secretaria do Patrimônio da União.

•	Interditadas: Áreas Interditadas, com restrições de uso e ingresso
•	de terceiros, para a proteção de povos indígenas isolados.

**Modalidades de Terras Indígenas**

Nos termos da legislação vigente (CF/88, Lei 6001/73 – Estatuto do Índio, Decreto n.º1775/96), as terras indígenas podem ser classificadas nas seguintes modalidades:
•	Terras Indígenas Tradicionalmente Ocupadas: São as terras indígenas de que trata o art. 231 da Constituição Federal de 1988, direito originário dos povos indígenas, cujo processo de demarcação é disciplinado pelo Decreto n.º 1775/96.

•	Reservas Indígenas: São terras doadas por terceiros, adquiridas ou desapropriadas pela União, que se destinam à posse permanente dos povos indígenas. São terras que também pertencem ao patrimônio da União, mas não se confundem com as terras de ocupação tradicional. Existem terras indígenas, no entanto, que foram reservadas pelos estados-membros, principalmente durante a primeira metade do século XX, que são reconhecidas como de ocupação tradicional. 

•	Terras Dominiais: São as terras de propriedade das comunidades indígenas, havidas, por qualquer das formas de aquisição do domínio, nos termos da legislação civil.

•	Interditadas: São áreas interditadas pela Funai para proteção dos povos e grupos indígenas isolados, com o estabelecimento de restrição de ingresso e trânsito de terceiros na área. A interdição da área pode ser realizada concomitantemente ou não com o processo de demarcação, disciplinado pelo Decreto n.º 1775/96.

**Reservas indígenas**

A União poderá estabelecer, em qualquer parte do território nacional, áreas destinadas a posse e ocupação pelos povos indígenas, onde possam viver e obter meios de subsistência, com direito ao usufruto e utilização das riquezas naturais, garantindo-se as condições de sua reprodução física e cultural.

Para constituição das Reservas Indígenas, adotam-se as seguintes etapas do processo de regularização fundiária:

•	Encaminhadas com Reserva Indígena (RI): Áreas que se encontram em procedimento administrativo visando sua aquisição (compra direta, desapropriação ou doação).

•	Regularizadas: Áreas adquiridas que possuem registro em Cartório em nome da União e que se destinam a posse e usufruto exclusivos dos povos indígenas.

**Aldeias Indígenas**

Segundo a FUNAI, se define como Aldeia Indígena a casa ou conjunto de casas ou malocas, podendo ainda ser entendido como morada, que serve de habitação para o indígena e aloja diversas famílias.

A Base Territorial considera aldeias indígenas de, no mínimo, 20 habitantes indígenas em uma ou mais moradias.

**NOTA IMPORTANTE:**
Em regra geral, as aldeias indígenas, estão contidas em terras indígenas. Entretanto, a FUNAI admite a existência de aldeias indígenas fora das terras indígenas.

### 3.1.2 Sistema de arquivos georreferenciados:

LIM_Terra_Indigena_A.shp – Terras Indígenas

Sistema de referência espacial: SIRGAS 2000 (SRS 4674)

Codificação da fonte de dados tabulares: ISO-8859-1 (latin1)

### 3.1.3 Descrição dos atributos dos sistemas de arquivos LIM_Terra_Indigena_A.shp (shapefiles):

* id_objeto – código da terra indígena

* nome – nome da terra indígena

* nomeabrev - nome abreviado

* Geometriaa - geometria

* perimetroo - perímetro oficial

* areaoficia – área oficial da terra indígena (ha)

* grupoetnic – nome dos grupos etnicos da terra indígena

* datasituac - data de quando foi estabelecido a situação

* situacaoju – fases do procedimento administrativo demarcatório das terras tradicionalmente ocupadas

nometi - nome da terra indígena

### 3.1.4 Inserção dos dados georreferenciados no Banco de Dados Espaciais `sbde` (via QGIS)

>Selecionar o menu _PGADMIN III>Plugins>PostGIS Shapefile and DBF loader 2.1_

>Clicar no botão _View connection details..._

>Inserir os parâmetros abaixo e depois clicar no botão _OK_

>Clicar no botão Add File

>Selecionar o arquivo de sistema shapefile tis_sirgas2000.shp que estão no diretório c:\SBDE e depois clicar no botão Open

>Clicar duas vezes no valor SRID de cada arquivo de sistema e configurar o SRID para 4674

>Clicar no arquivo de sistema e clicar no botão Options...

>Configurar a codificação do arquivo de caractere DBF como utf-8 e depois clicar no botão OK.
 
>Clicar no botão Import

>Verificar no Log Window se todos os arquivos foram importados corretamente.

>Verificar os dados importados no banco de dados:

Server Groups/Servers/Databases/sbde>Schemas>Public>Tables

