# Análise de E-commerce (Olist): O impacto da logística na satisfação do cliente

Esse é um projeto de análise de dados que desenvolvi para investigar um problema clássico de quem compra e vende online no Brasil: como a logística e os atrasos afetam a reputação de uma marca. 

Usei a base pública de dados do Olist (com mais de 100 mil pedidos entre 2016 e 2018) para entender onde estão os principais gargalos e o que os dados nos dizem sobre a experiência do cliente.

---

## O que eu descobri de principal

* **Atraso destrói a reputação:** Pedidos entregues no prazo têm uma avaliação média muito boa, de 4.29 de 5 estrelas. Mas quando o pedido atrasa, a nota despenca para 2.57. É uma queda de 40% na satisfação geral do cliente só por causa da logística.
* **A região faz muita diferença:** Fica muito clara a desigualdade logística no país. Enquanto clientes do Sul e Sudeste recebem suas compras em cerca de 8 a 12 dias, a galera do Norte e Nordeste chega a esperar, em média, 32 dias. 
* **Regra de Pareto na prática:** Apenas 5 estados (SP, RJ, MG, RS e PR) concentram 65% de todo o volume de vendas. Ou seja, otimizar a malha de entrega para essas regiões já resolve a maior parte do fluxo.
* **Crescimento acelerado e risco de churn:** A Olist teve um crescimento absurdo de 70x no volume de vendas durante 2017, com picos altíssimos na Black Friday. Porém, rodando uma análise RFM (Recência, Frequência e Valor Monetário), notei que 41% da base de clientes se encontra em um status de "Risco", o que é um alerta para a retenção.

---

## Como eu montei a análise (Stack)

Para processar os dados e chegar nesses resultados, eu dividi o fluxo nas seguintes ferramentas:

* **Python (Pandas, Matplotlib, Seaborn):** Fiz toda a parte de limpeza, análise exploratória (EDA), a segmentação RFM e criei alguns mapas interativos usando a biblioteca Folium.
* **SQL Server:** Usei para fazer queries mais pesadas, análises temporais e agregações geográficas para cruzar as tabelas do banco.
* **Power BI:** Conectei os dados tratados para criar dashboards executivos e facilitar a visualização dos cruzamentos de logística vs. satisfação.

---

## Dashboards

Criei duas visões principais no Power BI para resumir a história dos dados:

**1. Visão Geral: Crescimento e Distribuição Geográfica**
Aqui o foco foi mostrar a linha do tempo das vendas (2016-2018), quais são as categorias que mais vendem (Cama, Mesa e Banho liderando) e a concentração de pedidos por estado.

![Dashboard Crescimento](https://private-user-images.githubusercontent.com/177060690/555611039-6ef6a373-a91a-4a77-9f12-5466c5d7a4b6.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzU2ODQxMzIsIm5iZiI6MTc3NTY4MzgzMiwicGF0aCI6Ii8xNzcwNjA2OTAvNTU1NjExMDM5LTZlZjZhMzczLWE5MWEtNGE3Ny05ZjEyLTU0NjZjNWQ3YTRiNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDQwOFQyMTMwMzJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02OGI1YWViODVkYTVlMmNjMmMxYmJhNTA1OWMzNTAwOGE3NTBjODkyYzBhNjA0MmVkODM5NDg3ZjZmYjFiNmRiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.a6CaEn1raraO_eYeez8fQRo_sB4d1RII7zZP3iVUEKY)

**2. Visão Logística e Satisfação**
Neste painel fica visualmente claro o impacto do atraso nas notas dos clientes, além de trazer um mapa de calor com o tempo de entrega médio por região do Brasil.

![Dashboard Logística](https://private-user-images.githubusercontent.com/177060690/555610971-17e93c19-b7cf-4646-8222-02031d24d688.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzU2ODQxMzIsIm5iZiI6MTc3NTY4MzgzMiwicGF0aCI6Ii8xNzcwNjA2OTAvNTU1NjEwOTcxLTE3ZTkzYzE5LWI3Y2YtNDY0Ni04MjIyLTAyMDMxZDI0ZDY4OC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDQwOFQyMTMwMzJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00MWVkOGY5ZjU5MWZlNjU1NjgzZjJhOTJmMmExMjQwZGE2ODhlM2JlNDc3Y2NiZTBkMWFiMzMxNWI2ODE2OTE5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.kfSoE38mHvB7I2GBJEmakFkvo99IP0WviapP7ifSwNE)

---

## Como explorar os arquivos do projeto

Se você quiser ver o código ou rodar o dashboard na sua máquina, deixei tudo organizado:

* **Análise em Python (Notebook):** Como o GitHub não renderiza os mapas do Folium nativamente, recomendo visualizar o notebook completo [através do NBviewer clicando aqui](https://nbviewer.org/github/vvnvms/Analise-Olist-Ecommerce/blob/1b26da8c4bc5c5dbfd3db9e916a34900cfca4da6/Analise_Olist_Notebook.ipynb). O arquivo no repositório é o `Analise_Olist_Notebook.ipynb`.
* **Dashboard em Power BI:** É só baixar o arquivo `Analise_Olist_PBI.pbix` e abrir no Power BI Desktop para interagir com os gráficos.
* **Queries SQL:** Todo o código que usei no banco de dados está comentado no arquivo `QueryAnaliseOlist.sql`.

*Dataset original:* A base de dados utilizada é a [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), disponível no Kaggle.

---

## Sobre mim

Meu nome é **Vinicius Vecchiotti**, sou estudante de Ciência e Tecnologia na UFABC e estou em formação para atuar como Analista de Dados. 

Fique à vontade para me mandar um e-mail (viniciusvecchiotti@gmail.com), conectar comigo no [LinkedIn](https://www.linkedin.com/in/viniciusvecchiotti/) ou dar uma olhada em outros projetos no meu [Portfólio](https://vvecchiotti.vercel.app/).
