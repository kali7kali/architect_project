# ADR 0001 — Arquitetura conceitual, sem fornecedor ou tecnologia específica

- **Status:** Aceita
- **Funcionalidades:** F04, F05, F08
- **Origem:** decisão do autor do projeto

## Contexto

O projeto entrega o desenho e a justificativa da arquitetura de dados do Atacadão dos Esportes (cenário fictício), não uma implementação. Escolher produtos ou nuvem exigiria premissas de custo, equipe e contratos que o cenário não define.

## Decisão

Descrever a arquitetura por **padrões e componentes** (streaming/CDC, micro-batch, batch, camadas Raw/Curada/Agregada, Data Marts), sem citar fornecedor, produto ou nuvem. Frequências são dadas por classes, não por intervalos exatos.

## Alternativas consideradas

- **Escolher uma plataforma específica (nuvem ou on-premises):** daria concretude, mas prenderia o desenho a premissas não validadas.
- **Híbrido, com um produto de referência por camada:** aumenta o escopo e deixa o documento datado.

## Consequências

- (+) O desenho vale para qualquer tecnologia e é mais estável.
- (+) Foco na justificativa arquitetural.
- (−) A implementação exigirá uma fase de seleção de tecnologias, com metas de latência, disponibilidade e custo (**a definir**).
