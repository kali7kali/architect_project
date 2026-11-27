---
name: criar-prd
description: Cria ou revisa PRDs em português brasileiro, com funcionalidades rastreáveis, dependências e critérios de aceitação verificáveis. Use quando o usuário solicitar um PRD ou documento de requisitos de produto.
---

# Criar PRD

Produza ou revise um documento de requisitos de produto (PRD) em português brasileiro. Use as informações fornecidas pelo usuário e as fontes disponibilizadas como base; não trate exemplos como requisitos do produto.

## Processo

1. Identifique o produto, o problema, o público, os objetivos, o escopo e as restrições a partir do contexto disponível. Ao revisar um PRD existente, preserve decisões e identificadores válidos, alterando apenas o necessário.
2. Faça perguntas objetivas e agrupadas apenas sobre lacunas que impeçam decisões essenciais. Não peça novamente informações já fornecidas. Quando não houver resposta, registre a lacuna como **a definir**, sem apresentar suposições como fatos. Diferencie hipóteses identificadas pelo usuário de decisões confirmadas.
3. Organize as funcionalidades em IDs estáveis `F01`, `F02` etc. Relacione histórias, dependências e critérios de aceitação aos respectivos IDs. Quando útil, dê IDs estáveis também às histórias e aos critérios.
4. Descreva o escopo e as dependências apenas com evidências disponíveis. Prioridades e ondas devem refletir decisões ou restrições conhecidas; caso contrário, marque-as como **a definir**. Não confunda ausência de dependências confirmada com dependências ainda desconhecidas.
5. Escreva critérios observáveis e verificáveis, incluindo cenários de erro quando pertinentes. Não invente metas, prazos, capacidades, regras, integrações ou detalhes de implementação. Para métricas sem valores definidos, indique **a definir** e, quando conhecido, como serão medidas.
6. Revise a consistência entre problema, objetivos, histórias, funcionalidades e critérios. Sinalize decisões pendentes e conflitos relevantes no ponto apropriado do documento.

Adapte a profundidade ao contexto e mantenha as nove seções abaixo, mesmo que alguma contenha apenas **a definir**. Não crie um PRD de produto específico sem contexto suficiente; esclareça primeiro as informações essenciais.

## Estrutura do PRD

### 1. Resumo executivo

Apresente o produto ou iniciativa, o problema central, a solução proposta e o resultado esperado, conforme as informações disponíveis.

### 2. Problema e oportunidade

Descreva o problema, suas evidências, impactos e a oportunidade. Diferencie fatos conhecidos, hipóteses e lacunas.

### 3. Público-alvo

Identifique os públicos ou perfis relevantes, suas necessidades e contexto de uso. Marque detalhes não informados como **a definir**.

### 4. Objetivos e métricas mensuráveis

Para cada objetivo, registre a métrica, a forma de medição, a referência atual, a meta e o período de avaliação quando conhecidos. Marque cada campo ausente como **a definir**; não invente valores.

### 5. Histórias de usuário

Agrupe as histórias por funcionalidade e associe cada grupo ao respectivo ID. Quando houver informação suficiente, use: “Como [perfil], quero [necessidade], para [benefício]”. Indique dúvidas ou lacunas em vez de preencher elementos desconhecidos por conta própria.

### 6. Funcionalidades

Para cada funcionalidade, apresente:

- **ID e nome:** `F01`, `F02` etc. e uma descrição breve.
- **Consome:** entradas, dados ou serviços necessários, quando conhecidos.
- **Fornece:** saídas, dados ou resultados esperados, quando conhecidos.
- **Capacidades e regras:** comportamento e regras de negócio confirmados.
- **Experiência:** interação esperada para o público relevante.
- **Erros:** condições de falha e tratamento esperado, quando definidos.

Registre informações desconhecidas como **a definir**, sem pressupor uma solução técnica. Vincule cada funcionalidade às histórias e aos objetivos relevantes quando essa relação for conhecida.

### 7. Fora do escopo

Liste exclusões explicitamente definidas. Se não houver exclusões confirmadas, indique **a definir**, sem transformar itens não mencionados em exclusões.

### 8. Grafo de dependências, prioridades e ondas

Represente as dependências conhecidas entre IDs de funcionalidades em um grafo textual ou diagrama legível, com a direção explicada. Para cada funcionalidade, indique prioridade e onda de implementação quando definidas. Destaque dependências desconhecidas ou bloqueios; não atribua prioridade, sequência ou onda arbitrariamente. Se houver dependências circulares, sinalize o conflito.

### 9. Critérios de aceitação

Agrupe checklists por ID de funcionalidade. Cada item deve descrever um comportamento observável e um resultado verificável, com condições relevantes quando conhecidas. Inclua cenários de falha pertinentes se houver informação suficiente. Marque critérios dependentes de decisões ainda abertas como **a definir**; não os apresente como verificados.

## Verificação final

- As nove seções estão presentes e as lacunas relevantes estão explícitas.
- Cada história e checklist de aceitação aponta para a funcionalidade correspondente; referências a IDs existentes são consistentes.
- Funcionalidades com dependências conhecidas aparecem no grafo, sem confundir relações desconhecidas com inexistentes.
- Objetivos, métricas e critérios são verificáveis na medida em que os dados disponíveis permitem, sem números ou requisitos inventados.
