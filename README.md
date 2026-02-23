# Olist Analytics Pipeline (PostgreSQL + Power BI)

## Contexto
Este projeto simula um pipeline de dados de um e-commerce (dataset público Olist) para gerar um **Data Mart analítico** e um **dashboard executivo no Power BI**.

## Objetivo
Construir uma solução de ponta a ponta:
- Ingestão de dados (RAW)
- Tratamento e padronização (STAGING)
- Modelagem Dimensional (Star Schema)
- Views analíticas (ANALYTICS)
- Dashboard (Power BI conectado ao PostgreSQL)

## Tech Stack
- PostgreSQL
- Python (ETL)
- SQL (Data Modeling / Views)
- Power BI

## Arquitetura
RAW → STAGING → ANALYTICS → Power BI

## Estrutura do repositório
- `data/`: arquivos locais (não versionados)
- `etl/`: scripts de ingestão e transformação
- `sql/`: DDL e queries por camada (raw/staging/analytics)
- `powerbi/`: arquivos do Power BI (não versionados) + prints do dashboard
- `docs/`: diagramas e evidências

## Dataset
Olist Brazilian E-Commerce Public Dataset (Kaggle)

## Status
Em construção (projeto para portfólio e preparação para vagas de estágio/júnior).