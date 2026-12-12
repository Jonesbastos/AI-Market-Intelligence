# AI Market Intelligence — Hugging Face

Pipeline de Engenharia de Dados desenvolvido no Databricks para monitoramento e análise de modelos de Inteligência Artificial disponíveis no Hugging Face Hub.

## Objetivo

Monitorar os modelos de IA mais relevantes da plataforma, acompanhando indicadores de popularidade, downloads, curtidas, categorias e bibliotecas utilizadas.

O projeto transforma dados públicos da API do Hugging Face em informações estruturadas para análise de tendências do mercado de Inteligência Artificial.

## Arquitetura

O projeto utiliza a arquitetura Medallion:

- **Bronze:** armazenamento dos dados brutos extraídos da API.
- **Silver:** limpeza, padronização, validação e deduplicação dos registros.
- **Gold:** construção de tabelas analíticas para indicadores e visualizações.

## Pipeline e automação com Databricks Asset Bundles

O pipeline é orquestrado por um Job configurado como Databricks Asset Bundle.

Arquivos de configuração:

- `databricks.yml`: configuração do Bundle e do target `dev`.
- `resources/ai_market_intelligence_job.yml`: definição do Job, parâmetros, ambiente e dependências entre as tarefas.

O Job executa as etapas na seguinte ordem:

1. `extract_huggingface`: consulta a API e salva os arquivos na Landing.
2. `bronze_huggingface`: ingere os dados brutos na camada Bronze.
3. `silver_huggingface`: limpa, padroniza e valida os registros.
4. `gold_huggingface`: atualiza as tabelas analíticas Gold.

A tarefa de extração recebe os parâmetros `limit=100`, `sort=downloads` e `direction=-1`. As dependências `depends_on` garantem a execução sequencial das camadas.

### Validação e deploy

Com o Databricks CLI instalado e autenticado no workspace, os comandos utilizados são:

```bash
databricks bundle validate
databricks bundle deploy
```

A validação do Bundle foi concluída com sucesso. O deploy criou o recurso `job_ai_market_intelligence_bundle` no workspace Databricks.

### Evidência de execução

Após o deploy, foi realizada uma execução manual do Job pelo Databricks. As quatro tarefas — Extração, Bronze, Silver e Gold — finalizaram com sucesso (`Succeeded`). A execução completa levou aproximadamente 1 minuto e 34 segundos.

A agenda do Job criado pelo Bundle está inicialmente pausada; a execução manual foi utilizada para validar o pipeline sem iniciar uma agenda adicional.

## Dashboard

Acesse o dashboard interativo do projeto:

[Visualizar AI Market Intelligence — Hugging Face](https://dbc-44ac9302-5f20.cloud.databricks.com/dashboardsv3/01f1f5ae83391537a75749b15e5598c8/published?o=7474650989802347)

O acesso ao dashboard depende das permissões do workspace Databricks.

## Fonte de dados

- Plataforma: Hugging Face Hub
- API: https://huggingface.co/api/models
- Documentação: https://huggingface.co/docs/huggingface_hub

A coleta monitora os 100 modelos retornados pela API, ordenados por downloads.

A consulta utilizada acessa um endpoint público e não exige chave de API. Nenhum token de acesso do Hugging Face é necessário para esta coleta.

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
- Databricks Asset Bundles
- Databricks CLI
- Apache Spark
- PySpark
- Delta Lake
- Python
- SQL
- Hugging Face Hub API
- Arquitetura Medallion

## Considerações sobre os dados

Os downloads dos últimos 30 dias representam uma janela móvel, e não downloads diários.

Os indicadores apresentados refletem a amostra de modelos monitorada pela coleta, não a totalidade do Hugging Face Hub.

A evolução histórica será construída a partir das capturas realizadas ao longo do tempo.

## Autor

Jones Bastos

GitHub: https://github.com/Jonesbastos
