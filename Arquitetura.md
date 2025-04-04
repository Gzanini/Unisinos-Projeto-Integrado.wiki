# Arquitetura da Solução

A arquitetura do projeto **Crypto Data Platform** foi pensada para ser escalável, modular e de fácil manutenção, utilizando componentes de dados na nuvem.

## Camadas do Pipeline

O pipeline é dividido em três camadas principais:

### 1. Raw (Bruta)
- Armazena os dados originais coletados das APIs.
- Formato: JSON.
- Local: Google Cloud Storage (GCS), organizados por data.

### 2. Processed (Tratada)
- Contém os dados limpos e padronizados por scripts Python.
- Formato: CSV ou Parquet.
- Também armazenados no GCS.

### 3. BigQuery (Consumo)
- Dados finais carregados no BigQuery.
- Otimizados com particionamento por data e clustering por `symbol` ou outra coluna de análise.
- Servem como base para dashboards e análises.


## Tecnologias Utilizadas

| Componente     | Ferramenta             | Função                                      |
|----------------|------------------------|---------------------------------------------|
| Orquestração   | Apache Airflow         | Agendamento e execução das tarefas          |
| Armazenamento  | Google Cloud Storage   | Armazena arquivos brutos e tratados         |
| Data Warehouse | BigQuery               | Análises e visualizações com dados otimizados |
| Dashboards     | Looker Studio          | Visualizações interativas com dados do BQ   |
| Scripts        | Python                 | Lógica de ingestão e transformação          |


## Fluxo de Dados Explicado

O fluxo de dados do projeto segue uma sequência automatizada de etapas:

1. **APIs públicas**  
   O processo começa com a coleta de dados em APIs como CoinMarketCap e CoinGecko.

2. **Ingestão com Airflow**  
   Airflow orquestra as DAGs responsáveis por extrair os dados e salvá-los no GCS.

3. **Raw Layer no GCS**  
   Os dados brutos são armazenados na camada raw do GCS, organizados por data.

4. **Transformação com Python**  
   Scripts Python tratam os dados: padronizam colunas, validam formatos e limpam registros.

5. **Processed Layer no GCS**  
   Os dados tratados são salvos na camada processed, prontos para consumo analítico.

6. **BigQuery**  
   Os dados finais são carregados em tabelas otimizadas com particionamento e clustering.

7. **Visualização com Looker Studio**  
   Dashboards conectados ao BigQuery exibem KPIs e insights para os usuários finais.
