# Atacadão dos Esportes — Arquitetura de Dados

Projeto de arquitetura de dados conceitual para um e-commerce fictício, de grande porte, de artigos esportivos. Os dados, nomes e valores são simulados (100 mil pedidos por mês, jan–dez 2025). Não há código de aplicação: os entregáveis são documentos e diagramas.

A arquitetura cobre produtores e consumidores de dados, as camadas de Coleta, Processamento e Armazenamento, e um Data Warehouse (Raw, Curada e Agregada) com quatro Data Marts: Vendas, Marketing/Clientes, Logística/Estoque e Financeiro. Governança e LGPD entram em nível básico.

## Por onde começar

1. **Visão completa:** [docs/entrega/PROJETO-ARQUITETURA-DE-DADOS.md](docs/entrega/PROJETO-ARQUITETURA-DE-DADOS.md). Reúne cenário, atores, diagrama, camadas, Data Marts, ciclo de vida do dado, justificativa do DW, governança e dados simulados.
2. **Diagrama:** [docs/diagramas/arquitetura.png](docs/diagramas/arquitetura.png) (versão vetorial em `arquitetura.svg`).
3. **Decisões:** [docs/adr/](docs/adr/README.md), com o porquê de cada escolha arquitetural.

## Estrutura do repositório

```
docs/
  entrega/      Documento final consolidado
  prd/          PRD: o que e por quê (funcionalidades F01–F10)
  specs/        Uma spec por funcionalidade, com critérios de aceitação
  adr/          Decisões de arquitetura (0001–0010)
  diagramas/    Diagramas em Mermaid (.mmd) e imagens (PNG/SVG)
```

## Como o projeto foi construído (SDD)

O projeto segue Spec-Driven Development: a especificação é a fonte da verdade e os artefatos a implementam.

**PRD → Specs → Decisões (ADRs) → Entrega**

Os IDs de funcionalidade (`F01`–`F10`) e de critérios de aceitação (`Fxx-CAnn`) são estáveis e rastreiam o PRD, as specs e o documento final.

| ID | Spec | Tema |
|---|---|---|
| F01 | [negócio e cenário](docs/specs/F01-negocio-e-cenario.md) | Empresa, fluxo comercial e dores de dados |
| F02 | [atores](docs/specs/F02-atores.md) | Produtores e consumidores de dados |
| F03 | [dados simulados](docs/specs/F03-dados-simulados.md) | 15 tabelas, dicionário e amostras |
| F04 | [camadas de arquitetura](docs/specs/F04-camadas-de-arquitetura.md) | Coleta, Processamento e Armazenamento |
| F05 | [camadas do DW](docs/specs/F05-camadas-do-dw.md) | Raw, Curada e Agregada |
| F06 | [Data Marts](docs/specs/F06-data-marts.md) | Indicadores e fórmulas |
| F07 | [DW vs. relacional](docs/specs/F07-justificativa-dw-vs-relacional.md) | Justificativa do DW |
| F08 | [diagrama](docs/specs/F08-diagrama-arquitetura.md) | Diagrama com legenda |
| F09 | [ciclo de vida](docs/specs/F09-ciclo-de-vida-do-dado.md) | Do dado gerado ao descarte |
| F10 | [governança e LGPD](docs/specs/F10-governanca-e-lgpd.md) | Nível básico |

## Observações

- Arquitetura conceitual: sem fornecedor ou tecnologia específica. Pipelines, código e SQL estão fora do escopo.
- Governança e LGPD não constituem parecer jurídico; prazos de retenção são ilustrativos.
- Para regenerar as imagens a partir dos arquivos `.mmd`, use o Mermaid CLI (`@mermaid-js/mermaid-cli`).
