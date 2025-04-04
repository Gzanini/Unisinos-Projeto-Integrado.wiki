# Plano de Testes – Crypto Data Platform

Este documento apresenta o plano de testes definido para garantir que o projeto atenda aos requisitos funcionais e opere de forma estável e confiável.

A estratégia de testes está alinhada com os princípios do **Modelo V** de verificação e validação.

## Objetivos

- Verificar o correto funcionamento dos scripts e integrações.
- Validar que os dados coletados e processados atendem aos requisitos do projeto.
- Garantir performance, segurança e confiabilidade da plataforma.
- Testar o sistema como um todo em ambiente de desenvolvimento/sandbox.

## 1. Testes de Unidade

### O que testar?
- Funções Python responsáveis por chamadas à API, tratamento de dados e validações.

### Ferramentas:
- `pytest`
- `coverage.py` para medir a cobertura de código

### Estratégia:
- Criar testes para cada função isoladamente.
- Usar mocks para chamadas externas (ex: APIs).
- Garantir que entradas e saídas estejam corretas.

## 2. Testes de Integração

### O que testar?
- Comunicação entre os módulos: ingestão → transformação → carga no BigQuery.

### Ferramentas:
- Apache Airflow em ambiente local
- Buckets GCS e tabelas BigQuery simuladas

### Estratégia:
- Executar uma DAG completa com dados fictícios.
- Verificar se os arquivos foram salvos corretamente nas camadas `raw` e `processed`.
- Confirmar que a carga no BigQuery ocorre com sucesso.

## 3. Testes de Sistema

### O que testar?
- Todo o fluxo de dados operando como um sistema completo.

### Ferramentas:
- Airflow + GCS + BigQuery
- Monitoramento com Logging do GCP

### Estratégia:
- Validar comportamento com volumes reais de dados.
- Verificar performance e tempo de execução das DAGs.

## 4. Testes de Aceitação

### O que validar?
- Se o sistema atende às necessidades dos stakeholders (dashboards e estrutura dos dados).

### Ferramentas:
- Looker Studio (dashboards conectados ao BigQuery)
- Formulário de feedback ou entrevista com usuários

### Estratégia:
- Apresentar os dashboards e validar se os dados estão corretos.
- Ajustar visualizações ou estrutura de dados conforme feedback.

## Considerações sobre o Ambiente de Testes

- Os testes serão executados em ambiente local, Buckets GCS e tabelas BigQuery simuladas.
- Esse ambiente é separado da produção e permite testes seguros sem custo adicional.
