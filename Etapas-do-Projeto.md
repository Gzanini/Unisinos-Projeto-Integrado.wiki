# Etapas do Projeto

Abaixo estão listadas as principais etapas que estruturam o desenvolvimento do projeto **Crypto Data Platform**, com foco em engenharia de dados na nuvem.

## 1. Levantamento de Requisitos

- Reuniões com stakeholders para entender as necessidades do negócio.
- Definição das criptomoedas de interesse, métricas (preço, volume, market cap) e frequência de atualização.
- Documentação dos requisitos funcionais e não funcionais.

> Cuidados: alinhar as expectativas desde o início para evitar retrabalho técnico.


## 2. Definição da Arquitetura

- Escolha das tecnologias: Airflow, GCP (GCS + BigQuery), Python, Looker Studio.
- Definição das camadas de dados (raw, processed, consumo).
- Organização da estrutura de pastas e repositório.

> Cuidados: garantir escalabilidade, governança e facilidade de manutenção.


## 3. Ingestão de Dados

- Desenvolvimento de DAGs no Airflow para extrair dados das APIs (CoinMarketCap e CoinGecko).
- Salvamento dos dados brutos em JSON no GCS (raw layer), organizados por data.

> Cuidados: tratar limites de requisição da API, erros de rede e autenticação.

## 4. Transformação

- Scripts Python para limpar, padronizar e validar os dados.
- Armazenamento dos dados tratados na camada `processed` do GCS.

> Cuidados: validar tipos, evitar duplicidade, manter consistência nos schemas.

## 5. Carga no BigQuery

- Carregamento dos dados tratados para o BigQuery.
- Uso de particionamento por data e clustering por `symbol` para otimizar consultas.

> Cuidados: controlar custos com boas práticas e garantir qualidade dos dados.

## 6. Visualização

- Conexão das tabelas do BigQuery ao Looker Studio.
- Criação de dashboards com métricas chave e painéis interativos.

> Cuidados: aplicar filtros e permissões adequadas; garantir performance.

## 7. Monitoramento e Suporte

- Configuração de alertas no Airflow em caso de falhas.
- Monitor
