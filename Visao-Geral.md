# Visão Geral do Projeto

O projeto **Crypto Data Platform** tem como objetivo criar uma plataforma automatizada para coleta, tratamento e disponibilização de dados de criptomoedas.

Essa plataforma permitirá que analistas e produtos internos acessem dados confiáveis e organizados sobre o mercado cripto, facilitando a geração de insights e visualizações.

## Estrutura Geral da Solução

O pipeline do projeto está dividido em cinco grandes etapas:

1. **Ingestão de Dados**  
   Coleta de dados de APIs públicas (ex: CoinMarketCap, CoinGecko), armazenando os dados brutos no GCS.

2. **Transformação**  
   Scripts Python realizam limpeza, padronização e validação dos dados.

3. **Carga no BigQuery**  
   Dados tratados são carregados em tabelas no BigQuery, com otimizações como particionamento e clustering.

4. **Visualização**  
   Criação de dashboards no Looker Studio para análise de métricas de preço, volume, market cap, entre outros.

5. **Monitoramento**  
   Orquestração com Airflow, incluindo retries automáticos e alertas em caso de falhas.

---

## Público-Alvo da Plataforma

- **Analistas de dados**
- **Equipes de produto**
- **Stakeholders internos**
