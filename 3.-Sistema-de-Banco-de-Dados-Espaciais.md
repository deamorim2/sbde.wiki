(EM CONSTRUÇÃO)

Sistemas de Banco de Dados podem ser classificados de diversas formas dependendo do tipo de critério utilizado (Yeung & Hall, 2007).

De acordo com o modelo de dados, podemos citar os sistemas:

1) Hierárquico

2) Rede

3) Relacional

4) Orientado a Objeto

5) Objeto-Relacional e

6) NOSQL.

De acordo com a natureza dos dados armazenados, pode-se dividir os sistema de banco de dados em sistemas de banco de dados espaciais e não espaciais.

Os Sistemas de Banco de Dados ainda podem ser divididos nos tipos distribuídos e não distribuídos(desktop).

A ferramenta tecnológica utilizada nesse curso englobará o Sistema Gerenciador de Banco de Dados Objeto-Relacional distribuído PostgreSQL e a extensão espacial PostGIS.

Assim como o PostGIS, o Oracle Spatial é a extensão espacial para o Sistema Gerenciador de Banco de Dados Objeto-Relacional Oracle. Mas o que isso significa? O que torna um sistema de banco de dados convencionais em um sistema de banco de dados espaciais?

A resposta curta, é...

Os sistemas de bancos de dados espaciais armazenam e manipulam objetos espaciais como qualquer outro objeto no sistema de banco de dados.

A seguir, abordaremos brevemente a evolução dos sistema de dados espaciais e, em seguida, analisaremos três aspectos que associam dados espaciais a um sistema de banco de dados - tipos de dados, índices e funções.

Os tipos de dados espaciais referem-se aos formatos vetorial e raster. Ponto, Linha e Polígono são exemplos de dados  espaciais vetoriais. Uma imagem de satélite ou um modelo digital de elevação são exemplos de dados espaciais do tipo raster.

A indexação espacial multidimensional é utilizada para processamento eficiente de operações espaciais.

As funções espaciais, utilizadas em SQL, são para consultas de propriedades geométricas e relacionamentos espaciais.

Combinados, tipos de dados espaciais, índices espaciais e funções espaciais, fornecem uma estrutura flexível para desempenho e análise espaciais otimizadas, a partir de um grande volume de dados ou consultas complexas.

No início

Nas implementações de Sistemas de Informações Geográficas (SIG/GIS) de primeira geração, todos os dados espaciais são armazenados em arquivos planos e é necessário um software GIS especial para interpretar e manipular os dados. Esses sistemas de gerenciamento de primeira geração são projetados para atender às necessidades dos usuários, onde todos os dados necessários estão dentro do domínio organizacional. Eles são sistemas proprietários e autônomos construídos especificamente para manipulação de dados espaciais.

Os sistemas espaciais de segunda geração armazenam alguns dados em bancos de dados relacionais (geralmente o "atributo" ou partes não espaciais), mas ainda não possuem a flexibilidade oferecida com a integração direta.

Os verdadeiros sistemas de bancos de dados espaciais nasceram quando as pessoas começaram a tratar os recursos espaciais como objetos de banco de dados de primeira classe.

Os sistemas de banco de dados espaciais integram dados espaciais em um sistema de banco de dados objeto-relacional. O foco das aplicações muda do SIG para o Sistema de Banco de Dados Espaciais.

![](https://github.com/deamorim2/sbde/blob/master/wiki/arquitetura.png)

Nota:
No Brasil, o termo Sistema de Banco de Dados Geográficos é bem mais difundido que o termo Sistema de Banco de Dados Espaciais. Porém, os Sistemas de Banco de Dados Espaciais podem ser utilizado em aplicações além do mundo geográfico. Os bancos de dados espaciais são usados para gerenciar dados relacionados à anatomia do corpo humano, circuitos integrados de grande escala, estruturas moleculares e campos eletromagnéticos, entre outros.

2.1.2. Tipos de dados espaciais

Um banco de dados comum possui strings, números e datas. Um banco de dados espacial adiciona tipos adicionais (espaciais) para representar recursos geográficos. Esses tipos de dados espaciais abstraem e encapsulam estruturas espaciais, como limites e dimensões. Em muitos aspectos, os tipos de dados espaciais podem ser entendidos simplesmente como formas.

Os tipos de dados espaciais são organizados em uma hierarquia de tipos. Cada sub-tipo herda a estrutura (atributos) e o comportamento (métodos ou funções) do seu super-tipo.

2.1.3. Índices espaciais e caixas de encadernação

Um banco de dados comum fornece "métodos de acesso" - comumente conhecidos como índices - para permitir acesso rápido e aleatório a subconjuntos de dados. A indexação de tipos padrão (números, strings, datas) geralmente é feita com índices de árvores B. Uma árvore B divide os dados usando a ordem de classificação natural para colocar os dados em uma árvore hierárquica.

A ordem de classificação natural de números, cordas e datas é simples de determinar - cada valor é menor do que, maior ou igual a qualquer outro valor. Mas, como os polígonos podem se sobrepor, podem ser contidos um ao outro e estão dispostos em um espaço bidimensional (ou mais), uma árvore B não pode ser usada para indexá-los eficientemente. Os bancos de dados espaciais reais fornecem um "índice espacial" que, em vez disso, responde a pergunta "quais objetos estão dentro desta caixa delimitadora particular?".

Uma caixa delimitadora é o retângulo mais pequeno - paralelo aos eixos de coordenadas - capaz de conter uma determinada característica.

_images / boundingbox.png
Caixas de encadernação são usadas porque responder a pergunta "é A dentro de B?" É muito intensivo em computação para polígonos, mas muito rápido no caso de retângulos. Até mesmo os polígonos e as cordas mais complexas podem ser representados por uma simples caixa delimitadora.

Os índices devem ser realizados rapidamente para serem úteis. Então, em vez de fornecer resultados exatos, como fazem as árvores B, os índices espaciais fornecem resultados aproximados. A pergunta "quais linhas estão dentro desse polígono?" Será interpretada em vez disso por um índice espacial como "quais linhas possuem caixas de delimitação contidas dentro da caixa delimitadora deste polígono?"

Os índices espaciais reais implementados por vários bancos de dados variam amplamente. A implementação mais comum é o R-tree (usado no PostGIS), mas também há Quadtrees e índices baseados em grade implementados em outros bancos de dados espaciais.

2.1.4. Funções espaciais

Para manipular dados durante uma consulta, um banco de dados comum fornece funções como concatenar strings, executar operações de hash em strings, fazer matemática em números e extrair informações de datas. Um banco de dados espacial fornece um conjunto completo de funções para análise de componentes geométricos, determinação de relações espaciais e manipulação de geometrias. Essas funções espaciais servem de base para qualquer projeto espacial.

A maioria de todas as funções espaciais podem ser agrupadas em uma das seguintes cinco categorias:

Conversão: funções que se convertem entre geometrias e formatos de dados externos.
Gerenciamento: funções que gerenciam informações sobre tabelas espaciais e administração PostGIS.
Recuperação: Funções que recuperam propriedades e medidas de uma Geometria.
Comparação: Funções que comparam duas geometrias em relação à sua relação espacial.
Geração: funções que geram novas geometrias de outros.
A lista de funções possíveis é muito grande, mas um conjunto comum de funções é definido pelo OGC SFSQL e implementado (juntamente com funções úteis adicionais) pelo PostGIS.

2.2. O que é o PostGIS?
O PostGIS transforma o Sistema de Gerenciamento de Banco de Dados PostgreSQL em um banco de dados espacial, adicionando suporte para os três recursos: tipos espaciais, índices e funções. Como ele é criado no PostgreSQL, o PostGIS herda automaticamente recursos importantes da "empresa", bem como padrões abertos para implementação

2.2.1. Mas o que é PostgreSQL?

O PostgreSQL é um poderoso sistema de gerenciamento de banco de dados objeto-relacional (ORDBMS). É lançado sob uma licença de estilo BSD e, portanto, é um software livre e de código aberto. Tal como acontece com muitos outros programas de código aberto, o PostgreSQL não é controlado por nenhuma empresa, mas tem uma comunidade global de desenvolvedores e empresas para desenvolvê-lo.

O PostgreSQL foi projetado desde o início com a extensão de tipo em mente - a capacidade de adicionar novos tipos de dados, funções e métodos de acesso em tempo de execução. Por isso, a extensão PostGIS pode ser desenvolvida por uma equipe de desenvolvimento separada, mas ainda se integra muito firmemente no banco de dados central do PostgreSQL.

2.2.1.1. Por que escolher o PostgreSQL?

Uma questão comum de pessoas familiarizadas com bancos de dados de código aberto é "Por que o PostGIS não foi construído no MySQL?".

O PostgreSQL possui:

Confiabilidade comprovada e integridade transacional por padrão (ACID)
Suporte cuidadoso para padrões SQL (SQL92 completo)
Extensão de extensão e extensão de função plugável
Modelo de desenvolvimento orientado para a comunidade
Sem limites nos tamanhos das colunas (tuplas "toxas") para suportar grandes objetos GIS
Estrutura genérica do índice (GiST) para permitir o índice R-Tree
Fácil de adicionar funções personalizadas
Combinado, o PostgreSQL fornece um caminho de desenvolvimento muito fácil para adicionar novos tipos espaciais. No mundo proprietário, apenas o Illustra (agora o Informix Universal Server) permite uma extensão tão fácil. Isso não é coincidência; Illustra é um re-funcionamento proprietário da base de código original do PostgreSQL da década de 1980.

Como o caminho de desenvolvimento para adicionar tipos ao PostgreSQL era tão direto, fazia sentido começar lá. Quando o MySQL lançou tipos espaciais básicos na versão 4.1, a equipe PostGIS examinou seu código e o exercício reforçou a decisão original de usar o PostgreSQL. Como os objetos espaciais MySQL tiveram que ser pirateados em cima do tipo de seqüência de caracteres como um caso especial, o código MySQL foi espalhado por toda a base do código. O desenvolvimento do PostGIS 0.1 levou menos de um mês. Fazer um "MyGIS" 0.1 teria demorado muito e, como tal, talvez nunca tenha visto a luz do dia.

2.2.2. Por que não Shapefiles?

O shapefile (e outros formatos de arquivo) tem sido a maneira padrão de armazenar e interagir com dados espaciais desde que o software GIS foi primeiro escrito. No entanto, esses arquivos "planos" apresentam as seguintes desvantagens:

Os arquivos requerem software especial para ler e escrever. O SQL é uma abstração para acesso e análise de dados aleatórios. Sem essa abstração, você precisará escrever todo o código de acesso e análise você mesmo.
Usuários simultâneos podem causar corrupção. Embora seja possível escrever código extra para garantir que múltiplas escritas no mesmo arquivo não corrompem os dados, no momento em que você resolveu o problema e resolviu o problema de desempenho associado, você escreverá a melhor parte de um sistema de banco de dados. Por que não usar apenas um banco de dados padrão?
Perguntas complicadas requerem um software complicado para responder. Perguntas complicadas e interessantes (associações espaciais, agregações, etc.) que são expressáveis ​​em uma linha de SQL no banco de dados fazem exame de centenas de linhas de código especializado para responder ao programar contra arquivos.
A maioria dos usuários do PostGIS está configurando sistemas em que vários aplicativos deverão acessar os dados, de modo que ter um método de acesso SQL padrão simplifica a implantação e o desenvolvimento. Alguns usuários estão trabalhando com grandes conjuntos de dados; com arquivos, eles podem ser segmentados em vários arquivos, mas em um banco de dados eles podem ser armazenados como uma única tabela grande.

Em resumo, a combinação de apoio para vários usuários, consultas ad hoc complexas e desempenho em grandes conjuntos de dados são o que separa os bancos de dados espaciais dos sistemas baseados em arquivos.

2.2.3. Um breve histórico do PostGIS Em maio de 2001, a Refractions Research lançou a primeira versão do PostGIS. O PostGIS 0.1 teve objetos, índices e um punhado de funções. O resultado foi um banco de dados adequado para armazenamento e recuperação, mas não a análise. À medida que o número de funções aumentou, a necessidade de um princípio de organização tornou-se clara. A especificação "Recursos simples para SQL" (SFSQL) do Open Geospatial Consortium forneceu essa estrutura com diretrizes para nomeação e requisitos de funções. Com o suporte PostGIS para análise simples e junções espaciais, o Mapserver tornou-se o primeiro aplicativo externo a fornecer visualização de dados no banco de dados. Nos próximos anos, o número de funções PostGIS cresceu, mas seu poder permaneceu limitado. Muitas das funções mais interessantes (por exemplo, ST_Intersects (), ST_Buffer (), ST_Union ()) foram muito difíceis de codificar. Escrevendo-os a partir do zero prometeu anos de trabalho. Felizmente, surgiu um segundo projeto, o "Mecanismo de Geometria, Open Source" ou GEOS. A biblioteca GEOS fornece os algoritmos necessários para implementar a especificação SFSQL. Ao associar-se ao GEOS, a PostGIS forneceu suporte completo para o SFSQL pela versão 0.8. Com a capacidade de dados PostGIS cresceu, surgiu outro problema: a representação usada para armazenar geometria se mostrou relativamente ineficiente. Para objetos pequenos, como pontos e linhas curtas, os metadados na representação tinham até 300% de despesas gerais. Por razões de desempenho, foi necessário colocar a representação em uma dieta. Ao encolher o cabeçalho dos metadados e as dimensões necessárias, as despesas gerais são muito reduzidas. No PostGIS 1.0, esta representação nova, mais rápida e leve tornou-se o padrão. As atualizações recentes do PostGIS trabalharam na expansão da conformidade dos padrões, adicionando suporte para geometrias baseadas em curva e assinaturas de funções especificadas no padrão ISO SQL / MM. Através de um foco contínuo no desempenho, o PostGIS 1.4 melhorou significativamente a velocidade das rotinas de teste de geometria.

2.2.4. Quem usa PostGIS? Para uma lista completa de estudos de caso, veja a página de estudos de caso da PostGIS.

2.2.4.1. Institut Geographique National, FranceIGN é a agência nacional de mapeamento da França, e usa o PostGIS para armazenar o mapa topográfico de alta resolução do país, "BDUni". O BDUni tem mais de 100 milhões de recursos e é mantido por uma equipe de mais de 100 funcionários de campo que verificam as observações e adicionam novo mapeamento ao banco de dados diariamente. A instalação IGN usa o sistema transacional do banco de dados para garantir a consistência durante os processos de atualização e um sistema de espera quente para manter o tempo de atividade no caso de uma falha no sistema.

2.2.4.2. GlobeXplorerGlobeXplorer é um serviço baseado na web que oferece acesso on-line a petabytes de imagens globais de satélite e aéreas. O GlobeXplorer usa o PostGIS para gerenciar os metadados associados ao catálogo de imagens, então as consultas para imagens primeiro buscam o catálogo PostGIS para encontrar a localização das imagens relevantes, depois puxa as imagens do armazenamento e as devolve ao cliente. Ao construir seu sistema, o GlobeXplorer tentou outros bancos de dados espaciais, mas acabou por se instalar no PostGIS devido à ótima combinação de preço e desempenho que oferece.2.2.5. Quais aplicativos oferecem suporte ao PostGIS? A PostGIS tornou-se um banco de dados espacial amplamente utilizado, e o número de programas de terceiros que oferecem suporte ao armazenamento e recuperação de dados usando o mesmo aumentou também. Os programas que oferecem suporte ao PostGIS incluem software de código aberto e proprietário em sistemas de servidor e desktop.

REFERÊNCIAS BIBLIOGRÁFICAS

Casanova, M., et. al.: Bancos de Dados Geográficos. Cap. 1, pp. 11-52. MundoGEO. 2005

Yeung, A., Hall, G.: Spatial Database Systems. GeoJournal Library, vol 87(ch. 1), pp. 3-17. Springer, Heidelberd (2007)

Elmasri, R. Navathe, B. Fundamentals of Database Systems, Chapter 1, pp. 3-28. 6th ed. 2011
