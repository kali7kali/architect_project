# ADR 0002 — Data Warehouse em três camadas: Raw, Curada e Agregada

- **Status:** Aceita
- **Funcionalidades:** F05, F06, F07
- **Origem:** requisito do projeto (camadas Raw, Curada e Agregada)

## Contexto

O negócio integra 10 fontes, com 100 mil pedidos/mês e cerca de 10 milhões de eventos de navegação/mês. É preciso preservar o dado original, garantir qualidade e responder rápido a consultas frequentes, protegendo dados pessoais.

## Decisão

Organizar o DW em três camadas de qualidade crescente:

- **Raw:** cópia fiel da origem, com metadados de carga.
- **Curada:** dado limpo, padronizado, integrado e modelado.
- **Agregada:** métricas pré-calculadas com definição única.

Os Data Marts leem a Curada e a Agregada.

## Alternativas consideradas

- **Camada única:** mais simples, mas mistura dado bruto, regras e métricas; sem reprocessamento seguro.
- **Duas camadas (Raw + Curada):** perde o ganho de desempenho e de métrica única da Agregada.

## Consequências

- (+) Rastreabilidade, reprocessamento, qualidade e desempenho em separado.
- (+) Dados pessoais identificáveis restritos à Raw.
- (−) Mais armazenamento e mais etapas de carga a operar.
