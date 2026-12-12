# AI Market Intelligence — Hugging Face

Pipeline de Engenharia de Dados desenvolvido no Databricks para monitoramento e análise de modelos de Inteligência Artificial disponíveis no Hugging Face Hub.

## Objetivo

Monitorar os modelos de IA mais relevantes da plataforma, acompanhando indicadores de popularidade, downloads, curtidas, categorias e bibliotecas utilizadas.

O projeto busca transformar dados públicos da API do Hugging Face em informações estruturadas para análise de tendências do mercado de Inteligência Artificial.

## Arquitetura

O projeto utiliza a arquitetura Medallion:

- **Bronze:** armazenamento dos dados brutos extraídos da API.
- **Silver:** limpeza, padronização, validação e deduplicação dos registros.
- **Gold:** construção de tabelas analíticas para indicadores e visualizações.

## Dashboard

Acesse o dashboard interativo do projeto:

[Visualizar AI Market Intelligence — Hugging Face](https://dbc-44ac9302-5f20.cloud.databricks.com/dashboardsv3/01f1f5ae83391537a75749b15e5598c8/published?o=7474650989802347))

## Fonte de dados

- Plataforma: Hugging Face Hub
- API: https://huggingface.co/api/models
- Documentação: https://huggingface.co/docs/huggingface_hub

A coleta monitora os 100 modelos retornados pela API, ordenados por downloads.

## Indicadores analisados

- Total de modelos monitorados.
- Downloads nos últimos 30 dias.
- Downloads acumulados.
- Total de curtidas.
- Downloads por categoria de IA.
- Modelos por biblioteca.
- Modelos por mês de criação.
- Ranking dos modelos mais baixados.

## Tecnologias utilizadas

- Databricks
- Apache Spark
- PySpark
- Delta Lake
- Python
- SQL
- Hugging Face Hub API
- Arquitetura Medallion

## Dashboard

O dashboard foi desenvolvido no Databricks com indicadores, gráficos e tabela de ranking dos modelos monitorados.

## Considerações sobre os dados

Os downloads dos últimos 30 dias representam uma janela móvel, e não downloads diários.

Os indicadores apresentados refletem a amostra de modelos monitorada pela coleta, não a totalidade do Hugging Face Hub.

A evolução histórica será construída a partir das capturas realizadas ao longo do tempo.

## Autor

Jones Bastos

GitHub: https://github.com/Jonesbastos
