# Industrial Intelligence 360

**Industrial Operations & Maintenance Analytics | Databricks · PySpark · Spark SQL · Power BI**

![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

Solução analítica end-to-end para acompanhamento de produção, eficiência operacional e manutenção industrial. O projeto conecta ingestão, tratamento, qualidade de dados, modelagem dimensional e visualização interativa de uma planta industrial em 3D.

![Dashboard Industrial Intelligence 360](dashboard.png)

## Objetivo de negócio

Centralizar informações operacionais de fontes heterogêneas, identificar equipamentos críticos, acompanhar perdas de produção, priorizar investigações de manutenção e dar visibilidade aos custos estimados de indisponibilidade.

## Cenário e dados

A base é fictícia, criada para portfólio, e representa a Planta Joinville (PL01), de 01/09/2026 a 28/10/2026 às 14h. As fontes simulam dados mestres, MES, supervisório e sistema de manutenção; não há integração real com esses sistemas.

| Aba de origem | Registros brutos | Conteúdo |
|---|---:|---|
| cadastro_plantas | 1 | Planta industrial |
| cadastro_linhas | 3 | Linhas de produção |
| cadastro_equipamentos | 15 | Equipamentos e parâmetros técnicos |
| cadastro_causas | 15 | Causas e categorias de parada |
| apontamento_producao | 2.132 | Produção por data, turno e equipamento |
| eventos_parada | 462 | Eventos de indisponibilidade |
| ordens_manutencao | 384 | Ordens, prazos, status e custos |

Total: 3.012 registros nas sete abas operacionais e cadastrais, dos quais 2.978 são registros operacionais brutos. As inconsistências foram inseridas intencionalmente na base para exercitar Data Quality.

Linhas: Estamparia, Soldagem e Pintura e montagem. Turnos A (06h–14h), B (14h–22h) e C (22h–06h, atribuído à data de início). Não há produção aos domingos nem no turno C de sábado.

## Arquitetura

```mermaid
flowchart TD
    A[Excel: dados mestres, MES, supervisório e manutenção] --> B[Bronze: ingestão e rastreabilidade]
    B --> C[Silver: limpeza e validação]
    C --> Q[Quarentena de registros inválidos]
    C --> L[Log de qualidade]
    C --> D[Gold: dimensões, fatos e KPIs]
    D --> E[Power BI: modelo semântico]
    E --> F[DAX: serialização JSON]
    F --> G[Dashboard interativo 3D]
    D --> H[Exportação JSON opcional]
```

### Bronze — ingestão

- Leitura das sete abas com pandas e openpyxl, inicialmente como texto.
- Criação de tabelas Spark e gravação por sobrescrita.
- Metadados de origem: arquivo, aba, linha e timestamp de ingestão.

### Silver — qualidade e transformação

- Padronização de códigos, espaços, capitalização, datas, números e status.
- Tratamento de valores ausentes (refugo convertido para zero; causa ausente para NI).
- Deduplicação por chaves de negócio.
- Validação de equipamentos, datas, turnos, quantidades e intervalos de parada conforme regras implementadas.
- Quarentena de registros rejeitados de produção e paradas, com motivo.
- Registro de contagens e regras em `silver.dq_log`, com timestamp de execução.

### Gold — modelagem e regras de negócio

Cinco dimensões e quatro fatos estruturam a camada analítica.

| Tabela | Grão / finalidade |
|---|---|
| `dim_tempo` | Uma data; calendário analítico |
| `dim_planta` | Uma planta |
| `dim_linha` | Uma linha; meta por turno |
| `dim_equipamento` | Um equipamento; cadastro técnico |
| `dim_causa_falha` | Uma causa de parada |
| `fact_producao_diaria` | Data × turno × equipamento |
| `fact_eventos_parada` | Um evento de parada |
| `fact_ordens_manutencao` | Uma ordem de manutenção |
| `fact_indicadores_equipamento` | Uma fotografia por equipamento na data de referência |

O pipeline cruza intervalos de parada com janelas de produção para estimar tempo indisponível por turno. A meta por turno utiliza o ciclo ideal do equipamento de saída, 480 minutos planejados e fator de 85%. As metas são atribuídas apenas aos equipamentos de saída de linha, evitando somar metas de etapas intermediárias.

## Indicadores de desempenho

| Indicador | Regra implementada |
|---|---|
| Disponibilidade | Tempo operando / tempo planejado |
| Performance | Tempo padrão de produção / tempo operando |
| Qualidade | Peças boas / peças produzidas |
| OEE | Disponibilidade × Performance × Qualidade |
| MTBF | Horas operando / número de falhas |
| MTTR | Duração total das falhas em horas / número de falhas |
| Custo de parada | Duração em horas × custo horário do equipamento |
| Refugo | Peças produzidas − peças boas; taxa em relação à produção |
| Meta de produção | Capacidade teórica do equipamento de saída × 85% |
| Dias de atraso | Diferença entre data de referência e prazo da ordem aberta vencida |

Os indicadores percentuais são apresentados em porcentagem. Os KPIs por equipamento utilizam janela nominal de 30 dias; o custo de parada mensal considera o mês da data de referência. MTBF e MTTR consideram eventos classificados como falha. Os custos são estimativas da base simulada, não perdas financeiras reais.

## Monitoramento visual

O painel apresenta uma representação tridimensional da planta, seleção de equipamentos, alternância para planta baixa, centralização da visão, alertas, tabela de KPIs e acompanhamento de produção por linha e por dia. O uso de cores destaca condições anormais, com referência visual à ISA-101, sem alegação de certificação ou conformidade formal.

| Estado | Regra implementada no snapshot |
|---|---|
| 🔴 PARADA | Último evento de parada sem encerramento |
| 🟠 ATENÇÃO | Disponibilidade inferior a 85% ou ordem aberta vencida |
| ⚪ NORMAL | Demais condições |

A medida DAX `[Painel Dados]` serializa atributos, indicadores, séries de produção, causas de parada, eventos recentes e ordens abertas em JSON por equipamento. Inclui bases agregáveis de 30 dias, janela comparativa deslocada em sete dias, produção da data de referência e histórico de 14 dias.

## Tecnologias

- Databricks: ambiente de processamento e armazenamento analítico.
- Python, pandas, openpyxl, PySpark e Spark SQL: ingestão e transformação.
- Unity Catalog / Volumes: organização de camadas e arquivos de origem.
- Power BI e DAX: modelo de consumo e medidas.
- JSON: contrato de dados para o painel visual.
- Excel: fonte simulada de dados.

## Estrutura sugerida do repositório

```text
industrial-operations-analytics/
├── README.md
├── dashboard.png
├── base_industrial.xlsx
├── 00_config.py
├── 01_setup.py
├── 02_bronze.py
├── 03_silver.py
├── 04_gold.py
└── Painel Dados - consulta DAX.dax
```

## Como reproduzir

### Pré-requisitos

Ambiente Databricks com Spark, catálogo e permissões para criar schemas, tabelas e volumes; acesso ao Power BI Desktop e ao conector Databricks. O notebook Bronze utiliza pandas e openpyxl.

### Pipeline Databricks

1. Importe os arquivos Python como notebooks no mesmo diretório do workspace.
2. Execute `00_config.py` e configure os widgets `catalogo` (padrão `workspace`) e `data_referencia` (padrão `2026-10-28 14:00`).
3. Execute `01_setup.py` para criar os schemas e o volume. Os notebooks seguintes dependem das variáveis e da função `t()` da configuração: execute a configuração no contexto de cada notebook, por exemplo, com `%run ./00_config`, ou use um notebook orquestrador que compartilhe esse contexto.
4. Faça upload de `base_industrial.xlsx` para `/Volumes/<catalogo>/bronze/raw/`.
5. Execute `02_bronze.py`, `03_silver.py` e `04_gold.py`, nessa ordem.
6. Inspecione as tabelas Gold, o `dq_log` e as tabelas de quarentena quando existirem.

### Power BI

1. Conecte o Power BI às tabelas Gold do Databricks.
2. Configure os relacionamentos dimensionais conforme as chaves e os grãos das tabelas; crie a tabela `_Medidas`.
3. Abra a exibição de consulta DAX, cole o conteúdo de `Painel Dados - consulta DAX.dax`, execute e use a opção de adicionar as medidas ao modelo.
4. Verifique se a consulta retorna o JSON por equipamento.
5. Para reproduzir o painel completo, é necessário também o arquivo PBIX ou o código/configuração do visual 3D, não incluído neste conjunto de arquivos.

## Limitações e evolução

- Projeto de portfólio baseado em carga em lote e data de referência parametrizada; não representa monitoramento em tempo real.
- A implementação atual usa o último evento para definir parada aberta e considera qualquer ordem aberta vencida na flag `preventiva_vencida`. Revisar as regras caso a operação exija considerar todos os eventos abertos ou exclusivamente manutenção preventiva.
- A janela Gold possui limite inferior de data, mas não limite superior explícito; aplicar o corte superior e truncar eventos na referência ao reutilizar o pipeline com dados posteriores ao snapshot.
- Paradas simultâneas são somadas e limitadas ao tempo planejado; em produção, consolidar intervalos sobrepostos antes da soma para evitar dupla contagem.
- A medida DAX multiplica os indicadores percentuais por 100 na serialização; documentar a escala do contrato e conferir a conversão no visual consumidor.
- A variável DAX `vPDia` filtra a data de referência, não o turno corrente; validar o rótulo e a regra do indicador apresentado como turno atual.
- Próximos passos sugeridos: testes automatizados de qualidade e reconciliação, orquestração com Databricks Jobs, carga incremental, monitoramento de execução e publicação de uma demonstração do painel.

## Contexto do projeto

Projeto independente, educacional e de portfólio, sem vínculo com dados ou sistemas industriais reais. O objetivo é demonstrar competências de Data Engineering, Analytics Engineering, Data Quality e Business Intelligence aplicadas a um problema operacional.
