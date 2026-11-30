# Oi, eu sou o Rodrigo 👋

Trabalho com dados há mais de 10 anos. Comecei como **DBA Oracle**, passei por **ETL no BNDES** e fiquei sete anos construindo **soluções de BI e arquitetura de dados** na Inetum. Hoje estou colocando tudo isso a serviço da **Engenharia de Dados**, com Python, Airflow, dbt e Docker.

Gosto de pipelines que rodam sozinhos, dados que dá para confiar e dashboards que alguém realmente usa. Sei como o dado é consumido no outro lado, e isso muda a forma como eu construo o pipeline.

## 🔎 Em busca de

**Engenharia de Dados (nível pleno)**, em regime **remoto ou híbrido**.

## 🧰 Com o que eu trabalho

| Área | Tecnologias |
|---|---|
| **Linguagens** | SQL, PL/SQL, T-SQL, Python |
| **Bancos de dados** | PostgreSQL, Oracle, SQL Server, MySQL |
| **ETL e orquestração** | Airflow, Informatica PowerCenter, SSIS, Pentaho |
| **Transformação e qualidade** | dbt (modelos em camadas e testes) |
| **Modelagem** | Modelagem dimensional e Data Warehouse (Erwin, SSAS) |
| **BI e visualização** | Power BI, Metabase, Qlik, MicroStrategy, SAP BO, SSRS |
| **Infraestrutura** | Docker, Docker Compose, Git |
| **Nuvem** | AWS, Azure, GCP (bancos de dados) |

## ⭐ Projeto em destaque

### [pipeline-dados-bcb](https://github.com/rodrigoribeiroo/pipeline-dados-bcb)

Um pipeline de dados de ponta a ponta com dados públicos do Banco Central: **API → Python → PostgreSQL → dbt → Metabase**, orquestrado pelo **Airflow** e empacotado em **Docker Compose**. Sobe tudo com um único comando.

O que ele mostra na prática:

- **Carga incremental e idempotente:** rodar uma ou dez vezes dá o mesmo resultado, sem duplicar dados.
- **Orquestração de verdade:** agendamento diário, retentativas e dependência entre tarefas.
- **Modelagem em camadas com dbt:** staging e marts, com testes de qualidade automatizados.
- **Decisão de engenharia documentada:** um teste de variação extrema que avisa sem derrubar a carga, diferenciando erro de dado de evento real de mercado.
- **Reprodutível:** versões fixadas, credenciais fora do código e healthchecks.

## 🚧 Em andamento

### [lakehouse-bancario](https://github.com/rodrigoribeiroo/lakehouse-bancario)

Migração de um ambiente bancário fictício de **Informatica PowerCenter + Oracle Exadata** para **Databricks + Apache Spark**, em arquitetura medalhão, com foco em **reduzir o custo total (TCO)**. Junta o mundo que eu conheço bem com o lakehouse moderno.

- **Dados reais de mercado** (Banco Central, BrasilAPI, IBGE) e **dados pessoais sintéticos** calibrados por eles, respeitando a LGPD.
- **Ingestão incremental** com watermarks e **Auto Loader** para a camada Bronze em Delta Lake.
- **Deploy como código** com Databricks Asset Bundles, rodando no Databricks Free Edition.
- Próximos passos: SCD Tipo 2 com `MERGE`, marts de risco e fraude, mascaramento LGPD no Unity Catalog e comparativo de TCO.

## 🛣️ Trajetória

- **2019 a 2026 · Inetum:** soluções de BI, modelagem de dados, processos de ETL para o Data Warehouse, dashboards e automações em Python.
- **2019 · OWSE:** fluxos de ETL com Pentaho e dashboards em Power BI, incluindo treinamento de usuários.
- **2017 a 2019 · BNDES:** ETL com PowerCenter, PL/SQL e T-SQL, modelos analíticos e camadas semânticas em SAP BO e MicroStrategy.
- **2014 a 2017 · Mufalani IT Services:** DBA Oracle júnior, com backup e recovery, tuning, rotinas de carga com SSIS e automações em shell script.

## 🎓 Formação

- **Sistemas de Informação**, Unigranrio
- Formação Cientista de Dados e Master Power BI (Udemy)

## 🌎 Idiomas

Português (nativo), Inglês (básico, em evolução) e Espanhol (básico).

## 📬 Vamos conversar?

- 📧 [rodrigodeabreuribeiro@gmail.com](mailto:rodrigodeabreuribeiro@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/rodrigo-ribeiro-a56b988a/)

Se você tem uma vaga de dados em que eu possa ajudar, ou só quer trocar uma ideia sobre pipelines, manda uma mensagem. 🙂
