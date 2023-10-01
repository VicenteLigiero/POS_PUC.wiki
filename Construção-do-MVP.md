# Construção do MVP

## Relato Geral

Foi um grande desafio entregar esse MVP, por diversos motivos, pessoais e profissionais o tempo não foi um aliado, apesar de ter formação em TI, o processo de construção da infraestrutura foi difícil em diversos aspectos, foi preciso consultar muito material para entendimento dos passos a seguir para o correto encadeamento das soluções, de forma a funcionarem adequadamente.

A etapa que mais tive dificuldade foi a implantação da infraestrutura e ingestão dos dados via pipeline, as etapas de consultas e análises foram as mais fáceis, porém devido o tempo excessivo gasto na anterior, não pude fazer uma análise mais aprofundada e com um maior número de dados.

## Escolha da Plataforma

Por maior familiaridade com as ferramentas Microsoft, escolhi utilizar a plataforma Azure para a construção do MVP solicitado, mesmo tendo essa familiaridade, não foi tarefa fácil, mas obtive êxito, apesar disso, há pontos de melhorias a serem identificados e aplicados.

Essa plataforma se mostrou bem robusta e com bons recursos, além de vasto material para consulta, o que me foi muito útil, apesar de possuir diversos opções de bancos, eu optei pelo Synapse Analytics, essa escolha foi baseada principalmente no tempo disponível para construção do MVP.

## Construção da Solução

A construção de toda a infra estrutura foi bem desafiador e enriquecedora de conhecimento, precisei pesquisar bastante, errei bastante para poder acertar na implantação do Data Factory, Synapse, Blob Storage e demais serviços necessários, a etapa que mais me consumiu tempo foi a construção do Pipeline.

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/db74af09-5d07-42e5-a675-793f33aa037e)


## Implantação da Plataforma

A implantação mesmo com todas as facilidade da plataforma, requer tempo e conhecimento, para o correto encadeamento dos recursos corretos, para que forneçam as ferramentas adequadas para que todo o processo de consumo de dados funcione conforme o esperado. Devido o tempo, acabei não documentando os erros que deparei durante esse processo.

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/26a53430-cac2-4c82-8dd1-ebfd4d295c5a)


## Escolha dos Dados

Pesquisei algumas bases de dados, mas optei pela base de contratos disponíveis no Portal da Transparência do Governo Federal, a escolha desse processo foi baseado em minha experiência, uma vez que tenha certa familiaridade com esse processo.

## Ingestão 

Essa foi a etapa mais complexa, inicialmente tentei fazer por API, mas o processo de cadastro e liberação de acesso do Portal da Transparência é muito lento, o que dificultou muito, devido a isso, acabei abandonando essa opção.

Para contorno, baixei os arquivos .csv e criei uma storage para armazenamento e consumo via pipeline para ingestão, depois de várias tentativas, acertei a criação do pipeline e conjunto de dados que realiza a ingestão no Synapse.

### Pipeline

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/2d0854b0-651b-4879-862c-5001971129a7)

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/28658a48-6912-4a33-a970-287b98387785)

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/159e21d5-e22c-4373-acc4-178213c847b2)

### Conjunto de Dados

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/84a37b3a-6458-4b52-a15a-eb9460c7f513)

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/e77b5f90-a47a-4971-a23d-476c8c7cb548)

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/633f86e8-0dd9-4d72-9907-4ff39e58686d)

## Consultas

Após vencida a etapa de implantação e ingestão dos dados, construí as consultas no Banco de Dados, de forma a obter os dados a serem analisados nas etapas posteriores.

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/b30a80df-2fbb-4b33-86b0-27523ad1ea6f)


Apresentação dos Dados

Para facilitar a análise dos dados, usei o Power BI Desktop, para construção dos gráficos com base no resultado das querys desenvolvidas.

Painel em Power BI

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/825d745c-6bb5-4ad4-ab98-7b978b96566a)

![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/bc1caf2e-423a-4d49-a218-43845ebccbbb)


![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/c9e189dc-cef1-4827-8703-db1ac562ea63)


![image](https://github.com/VicenteLigiero/POS_PUC/assets/146492385/b926f6e6-4188-4280-a3cd-90260ecbcd7e)


Análise dos Dados

Com base no Painel desenvolvido, realizei as análises do processo de contratação realizado pelo Governo Federal, o tempo para essa etapa, foi bem curto, o que me limitou aprofundar em alguns pontos, para melhor explicação.

Conclusão

De forma geral, foi boa experiência, com um pouco mais de tempo, é possível agregar mais valor.

Referências

https://learn.microsoft.com/en-us/azure/data-factory/quickstart-get-started
https://learn.microsoft.com/pt-br/azure/synapse-analytics/overview-what-is
https://learn.microsoft.com/en-us/azure/data-factory/parameterize-linked-services?tabs=data-factory
https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/tutorial-data-analyst
https://learn.microsoft.com/pt-br/azure/storage/blobs/authorize-data-operations-portal
https://learn.microsoft.com/pt-br/azure/open-datasets/overview-what-are-open-datasets