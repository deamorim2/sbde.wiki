# 3 Implementação de Classes Georreferenciadas

## 3.1 Análise dos Dados de Entrada

### 3.1.1 Resumo:

Os dados de entrada compreendem os sistemas de arquivos com dados georreferenciados no formato shapefile das Terras Indígenas do Brasil.

Terras Indígenas Tradicionalmente Ocupadas

De acordo com a Constituição Federal vigente, os povos indígenas detêm o direito originário e o usufruto exclusivo sobre as terras que tradicionalmente ocupam.

Fases do procedimento demarcatório das terras tradicionalmente ocupadas

As fases do procedimento demarcatório das terras tradicionalmente ocupadas, abaixo descritas, são definidas por Decreto da Presidência da República e atualmente consistem em:

•	Em estudo: Realização dos estudos antropológicos, históricos, fundiários, cartográficos e ambientais, que fundamentam a identificação e a delimitação da terra indígena.

•	Delimitadas: Terras que tiveram os estudos aprovados pela Presidência da Funai, com a sua conclusão publicada no Diário Oficial da União e do Estado, e que se encontram na fase do contraditório administrativo ou em análise pelo Ministério da Justiça, para decisão acerca da expedição de Portaria Declaratória da posse tradicional indígena.
•	Declaradas: Terras que obtiveram a expedição da Portaria Declaratória pelo Ministro da Justiça e estão autorizadas para serem demarcadas fisicamente, com a materialização dos marcos e georreferenciamento.

•	Homologadas: Terras que possuem os seus limites materializados e georreferenciados, cuja demarcação administrativa foi homologada por decreto Presidencial.

•	Regularizadas: Terras que, após o decreto de homologação, foram registradas em Cartório em nome da União e na Secretaria do Patrimônio da União.

•	Interditadas: Áreas Interditadas, com restrições de uso e ingresso
•	de terceiros, para a proteção de povos indígenas isolados.

Modalidades de Terras Indígenas

Nos termos da legislação vigente (CF/88, Lei 6001/73 – Estatuto do Índio, Decreto n.º1775/96), as terras indígenas podem ser classificadas nas seguintes modalidades:
•	Terras Indígenas Tradicionalmente Ocupadas: São as terras indígenas de que trata o art. 231 da Constituição Federal de 1988, direito originário dos povos indígenas, cujo processo de demarcação é disciplinado pelo Decreto n.º 1775/96.

•	Reservas Indígenas: São terras doadas por terceiros, adquiridas ou desapropriadas pela União, que se destinam à posse permanente dos povos indígenas. São terras que também pertencem ao patrimônio da União, mas não se confundem com as terras de ocupação tradicional. Existem terras indígenas, no entanto, que foram reservadas pelos estados-membros, principalmente durante a primeira metade do século XX, que são reconhecidas como de ocupação tradicional. 

•	Terras Dominiais: São as terras de propriedade das comunidades indígenas, havidas, por qualquer das formas de aquisição do domínio, nos termos da legislação civil.

•	Interditadas: São áreas interditadas pela Funai para proteção dos povos e grupos indígenas isolados, com o estabelecimento de restrição de ingresso e trânsito de terceiros na área. A interdição da área pode ser realizada concomitantemente ou não com o processo de demarcação, disciplinado pelo Decreto n.º 1775/96.

Reservas indígenas

A União poderá estabelecer, em qualquer parte do território nacional, áreas destinadas a posse e ocupação pelos povos indígenas, onde possam viver e obter meios de subsistência, com direito ao usufruto e utilização das riquezas naturais, garantindo-se as condições de sua reprodução física e cultural.

Para constituição das Reservas Indígenas, adotam-se as seguintes etapas do processo de regularização fundiária:

•	Encaminhadas com Reserva Indígena (RI): Áreas que se encontram em procedimento administrativo visando sua aquisição (compra direta, desapropriação ou doação).

•	Regularizadas: Áreas adquiridas que possuem registro em Cartório em nome da União e que se destinam a posse e usufruto exclusivos dos povos indígenas.

Aldeias Indígenas

Segundo a FUNAI, se define como Aldeia Indígena a casa ou conjunto de casas ou malocas, podendo ainda ser entendido como morada, que serve de habitação para o indígena e aloja diversas famílias.

A Base Territorial considera aldeias indígenas de, no mínimo, 20 habitantes indígenas em uma ou mais moradias.

NOTA IMPORTANTE:Em regra geral, as aldeias indígenas, estão contidas em terras indígenas. Entretanto, a FUNAI admite a existência de aldeias indígenas fora das terras indígenas.

### 3.1.2 Sistema de arquivos georreferenciados:

tis_sirgas2000.shp – Terras Indígenas

Sistema de referência espacial: SIRGAS 2000 (SRS 4674)

Codificação da fonte de dados tabulares: UTF-8

### 3.1.3 Descrição dos atributos dos sistemas de arquivos tis_sirgas2000.shp (shapefiles):

TERRAI_COD – código da terra indígena
TERRAI_NOM – nome da terra indígena
ETNIA_NOME – nome das etnias da terra indígena
MUNICIPIO_ - munícipios que cruzam a terra indígena
UF_SIGLA – siglas das Unidades da Federação que cruzam a terra indígena
SUPERFICIE – área da terra indígena (ha)
FASE_TI – fases do procedimento administrativo demarcatório das terras tradicionalmente ocupadas
MODALIDADE – modalidades de terras indígenas
REESTUDO_T – Existência de reestudo
SUPERFIC_1 – superfície



>Abrir o programa _PGADMIN III_

>Clicar duas vezes na conexão _PostgreSQL 9.x_

>Clicar duas vezes no item _Database_