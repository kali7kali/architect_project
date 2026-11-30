# ADR 0010 — Governança e LGPD como camada transversal, em nível básico

- **Status:** Aceita
- **Funcionalidades:** F10, F09, F05
- **Origem:** decisão do autor do projeto (nível básico, legislação brasileira e práticas de mercado)

## Contexto

O negócio trata dados de clientes, inclusive potencialmente de menores de idade (loja para todos os públicos). Conformidade tratada só ao final gera retrabalho e risco.

## Decisão

Aplicar governança e LGPD **em todas as etapas**, em nível básico:

- papéis: controlador, operadores, encarregado (DPO), dono do dado e guardião técnico (C07);
- classificação dos dados, finalidade e base legal;
- acesso por perfil, com menor privilégio;
- retenção e descarte ilustrativos (5 anos fiscais; 6 meses para navegação identificada) em todas as camadas;
- direitos do titular atendidos via linhagem;
- catálogo, qualidade e auditoria.

Fica fora do escopo o aprofundamento jurídico; o conteúdo não é parecer jurídico e prazos reais dependem do jurídico e da área fiscal.

## Alternativas consideradas

- **Tratar ao final do projeto:** exigiria refazer processos e acessos.
- **Aprofundamento jurídico completo:** fora do escopo e da competência do projeto.

## Consequências

- (+) Conformidade por desenho e menor risco.
- (−) Controles adicionais em todas as etapas; prazos de retenção a validar com o jurídico.
