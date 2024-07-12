Sprint: Engenharia de Dados

INTRDUÇÃO COMPLETA DO MVP

Com base no objetivo real deste MVP procurei explorar as transações de vendas online em diferentes categorias de produtos na Ásia. Procurando testar a minha hipótese com qualidade e estando no caminho certo de torná-la o produto final entendi que que o MVP deveria gerar valor para o negócio desde seu início. Com isso procurei criar uma hipótese boa o bastante para que as pessoas, que correspondem ao meu público alvo, pudessem fazer a melhor validação possível e pagar por ela.


1. Busca pelos dados

Nesta fase, após fazer uma pesquisa pela internet consegui achar uma base de dados que considerei interessante e condizente com as perguntas que gostaria de responder e o baixei localmente.

Base de Dados: Kaggle (https://www.kaggle.com/datasets/shreyanshverma27/online-sales-dataset-popular-marketplace-data)


<img width="1782" alt="Print1" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/b36db3c8-706b-4584-929b-7c2549575225">


2. Coleta de Dados

Nesta fase, com o dado definido procurei coletá-lo e armazená-lo na cloud (Databrickd).



<img width="1785" alt="Print2" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/34eb2508-6719-47e7-9149-a2af62d2c5d1">




<img width="1788" alt="Print3" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/aecaf58f-9524-4ad2-b22c-cebf76caa093">




<img width="1786" alt="Print4" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/0cb82982-8fa4-45d5-9cd7-a09dda4f3d3b">




Após manuseá-lo criei uma nova tabela.

<img width="1786" alt="Print5" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/167545c1-32d3-43c1-b9fe-4b0c64f348b4">




3. Modelagem

Nesta fase, os dados já se encontravam configurados de forma satisfatória e por isso não vi necessidade de nova alteração.


<img width="1785" alt="Print6" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/67d516de-f59e-44b7-b815-5dcd3c7d8011">


Lembrando que os dados haviam sido baixados localmente do site "Kaggle (https://www.kaggle.com/datasets/shreyanshverma27/online-sales-dataset-popular-marketplace-data)" e disponibilizados no Databrics de forma manual.


4. Carga

Nesta fase, conforme print abaixo procurei descrever o processo através de imagens. Porém, meus dados brutos já estavam bem organizados e com isso fiz alterações não muito radicais visando apenas mostrar o entendimento que tive do processo.

<img width="1739" alt="Arquitetuta Medalhao" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/534c4507-9c7a-4382-a691-eebd8dc8644a">




BRONE / SILVER / GOLD


<img width="1321" alt="PrintBronze" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/94b1e75e-ee9b-4258-879c-42c12bf39037">


<img width="1283" alt="PrintGold" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/b2316efb-7e18-4b93-8aac-739483f43cb1">



<img width="1788" alt="Print3" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/49f3396e-a114-49f8-9cc2-89feac280232">


5. Análise

 - Qualidade de dados - Os dados trabalhados estavam bem distribuídos e curados mesmo antes de subir para cluster, porém, para demonstrar que não encontrei problemas resolvi apagar algumas colunas que não estavam sendo contempladas nas perguntas a serem respondidas.


<img width="1296" alt="PrintAntesdeapagartable" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/ff097cd1-8b4c-4733-a592-6f06445df48e">


  - Solução do problema - Respondi algumas perguntas elencadas no início do projeto e tentei respondê-las da forma mais sucinta possível.

 - Quais categorias de produtos são vendidos na Asia com cartão de crédito ordenando pela quantidade vendida? 
 A ideia é adaptar as campanhas de marketing local.

<img width="1281" alt="PrintPergunta1" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/de0d1f62-00c3-4d11-a9fc-70422e920e0a">


 - Quais são os produtos mais populares das regiões?
 A ideia é identificar os produtos com mais aceitação de definir novas políticas de recomendação para os mesmos.

<img width="894" alt="Captura de Tela 2024-07-08 às 15 24 28" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/7b2835c5-2299-498a-9936-9ddeace33975">



 - Em que o método de pagamento na Asia poderia impactar no volume de vendas?
 A ideia é saber qual meio de pagamento estaria precisando de mais atenção e com isso realizar novas campanhas para estimular seu uso. Neste caso foi analisado que o meio de pagamento PayPal precisava de uma atenção muito maior na Ásia, já que não houve venda com esse método.


<img width="1264" alt="Asiacredito" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/dad4a5d3-c58d-4e4f-a989-581869a2e0a9">



<img width="1266" alt="Asiadebito" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/5984fe10-3bcc-42d4-8e63-c1817133326e">



<img width="1281" alt="AsiaPayPal" src="https://github.com/sandro003/Sprint-Engenharia-de-Dados/assets/45487327/ef32ee3d-3c46-451a-9836-f08d7844714e">




AUTOAVALIAÇÃO

Neste MVP deparei com algumas situações que até então nem se quer imaginava que teria e vou tentar contextualizar abaixo bem como algumas dores operacionais que tive.

1- Da elaboração das perguntas - Achei muito difícil elaborar as perguntas certas já que não possuo conhecimento de marketing, vendas e também não conhecia o mercado e quem compraria/consumiria o produto, ou seja, não possuía uma visão de negócio.

2- Uma vez com algumas perguntas elencadas fui buscar uma base de dados confiável e segura e optei por seguir a indicação do curso.

3- Baixei o arquivo csv localmente e depois fiz a ingestão dos dados no Databricks de forma manual.

4- Uma vez na cloud criei uma tabela usando o modelo de dados em Esquema Estrela para manuseio e, lá na frente, percebi que havia cometido um erro ao não corrigir alguns campos na tabela que vieram como "string" e só fui perceber quando deu erro "null" ao fazer a consulta no banco. O problema foi corrigido.

5- Em relação ao Databricks percebi que o mesmo matava meu cluster toda vez que ele ficava inativo por muito tempo e como paliativo tive que clonar o cluster e refazer todo o processo de subida dos arquivos sempre que conectava na plataforma.



BIBLIOGRAFIA:

Arquitetura medallion. Databricks, 2024. Disponível em: https://www.databricks.com/br/glossary/medallion-architecture. Acesso em: 08/07/2024.

Evolution to the Data Lakehouse. Databricks, 2024. Disponível em: https://www.databricks.com/blog/2021/05/19/evolution-to-the-data-lakehouse.html. Acesso em: 08/07/2024.

Medallion architecture: best practices for managing Bronze, Silver and Gold. Piethein Medium, 2023. Disponível em: https://piethein.medium.com/medallion-architecture-best-practices-for-managing-bronze-silver-and-gold-486de7c90055. Acesso em: 08/07/2024.

Online Sales Dataset - Popular Marketplace Data. Kaggle, 2021. Disponível em: https://www.kaggle.com/datasets/shreyanshverma27/online-sales-dataset-popular-marketplace-data. Acesso em: 01/07/2024.

Conectando o Power BI ao Databricks (Serverless). Youtube, 2023. Disponível em: https://www.youtube.com/watch?v=Bf4eYxhOpJU. Acesso em: 20/06/2024

Databricks: o que é e para que serve?. Alura, 2023. Disponível em: https://www.alura.com.br/artigos/databricks-o-que-e-para-que-serve. Acesso em: 11/06/2024.

