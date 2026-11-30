# Registro de decisões de arquitetura (ADRs)

Decisões relevantes do projeto de arquitetura de dados do Atacadão dos Esportes. Cada ADR traz contexto, decisão, alternativas e consequências, e referencia as funcionalidades (`Fxx`) afetadas.

| ADR | Decisão | Funcionalidades |
|---|---|---|
| [0001](0001-arquitetura-conceitual-sem-fornecedor.md) | Arquitetura conceitual, sem fornecedor | F04, F05, F08 |
| [0002](0002-dw-em-tres-camadas.md) | DW em três camadas: Raw, Curada e Agregada | F05, F06, F07 |
| [0003](0003-raw-imutavel.md) | Raw imutável (append-only) | F05, F09, F10 |
| [0004](0004-modelo-dimensional-na-curada.md) | Modelo dimensional (estrela) na Curada | F05, F06 |
| [0005](0005-coleta-por-classes.md) | Coleta por classes: streaming/CDC, micro-batch e batch | F04, F08, F09 |
| [0006](0006-quatro-data-marts.md) | Quatro Data Marts por área | F06, F02, F08 |
| [0007](0007-definicao-unica-de-metricas.md) | Definição única de métricas, com dono | F06, F05, F07 |
| [0008](0008-mascaramento-raw-para-curada.md) | Mascaramento na passagem Raw → Curada | F10, F04, F05, F09 |
| [0009](0009-dimensoes-versionadas.md) | Dimensões versionadas (produto e cliente) | F05, F06, F07 |
| [0010](0010-governanca-e-lgpd-transversal.md) | Governança e LGPD transversais, nível básico | F10, F09, F05 |

Todas com status **Aceita**.
