# Descrição dos Módulos

A plataforma foi organizada em módulos independentes que se conectam para formar um pipeline automatizado e confiável. Abaixo, explicamos o papel de cada módulo dentro do fluxo de dados.

## 1. Ingestão de Dados

- Extrai dados de APIs públicas como CoinMarketCap e CoinGecko.
- As requisições são feitas via scripts Python e agendadas por DAGs no Apache Airflow.
- Os arquivos JSON retornados são armazenados no Google Cloud Storage (GCS), na **camada raw**, organizados por data.

## 2. Transformação

- Os dados brutos da camada raw passam por uma etapa de limpeza e padronização.
- Utiliza scripts Python para:
  - Remover nulos ou duplicidades.
  - Padronizar nomes de colunas e formatos de data.
- O resultado é salvo no GCS na **camada processed**.

## 3. Carga no BigQuery

- Os dados tratados são carregados no BigQuery para análise.
- As tabelas são **particionadas por data** e **clusterizadas por colunas como `symbol`** para otimizar performance e reduzir custos.

> Particionamento e clustering permitem que o BigQuery leia menos dados em cada consulta, tornando tudo mais rápido e barato.

## 4. Visualização

- As tabelas do BigQuery são conectadas ao Looker Studio.
- Dashboards são criados para exibir métricas como:
  - Preço atual
  - Volume de negociação
  - Capitalização de mercado
  - Variação de preços por período

## 5. Monitoramento

- As DAGs do Airflow possuem lógica de retries e falhas tratadas.
- Alertas por e-mail ou Slack são configurados em caso de erros nas execuções.
- Logs são organizados para facilitar troubleshooting e análise de falhas.

