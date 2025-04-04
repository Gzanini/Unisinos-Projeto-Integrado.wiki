# Tecnologias Utilizadas

O projeto **Crypto Data Platform** foi desenvolvido com base em ferramentas modernas de engenharia de dados, priorizando automação, escalabilidade e integração em nuvem.

## Infraestrutura e Armazenamento

### **Google Cloud Storage (GCS)**
- Utilizado para armazenar os dados brutos (raw) e tratados (processed).
- Organização dos arquivos por data, no formato JSON e CSV.

### **BigQuery**
- Armazena os dados finais otimizados para análise.
- Uso de **particionamento por data** e **clustering por colunas como `symbol`** para performance e economia.
- Fonte principal dos dashboards.

## Orquestração e Pipeline

### **Apache Airflow**
- Responsável por orquestrar as etapas de ingestão, transformação e carga.
- DAGs escritas em Python, com agendamento diário.
- Configuração de retries e alertas em caso de falha.

## Visualização de Dados

### **Looker Studio**
- Ferramenta de BI integrada ao BigQuery.
- Utilizada para criação de dashboards com métricas de mercado e variações de preço.
- Interface amigável para usuários não técnicos.

## Linguagem de Programação

### **Python**
- Usada para escrever scripts de ingestão e transformação.
- Modularização com funções auxiliares para reuso de lógica.
- Compatível com operadores personalizados no Airflow.

## Testes Automatizados
- Scripts de testes mantidos na pasta `tests/`.
- Verificações básicas das funções de transformação.


