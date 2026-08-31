# SaaS Analytics Platform v2 — Paperclip Execution Package

Pacote operacional para implementar uma plataforma de analytics multi-SaaS usando Paperclip, GA4, PostHog, Meta, TikTok e BigQuery.

## Objetivo
Executar a implantação através de tarefas Kanban pequenas e auditáveis, com dependências, critérios de aceite, evidências e gates de QA/deploy.

## Produtos iniciais
- `ecommerce`
- `jobs`
- `creator-platform`

A arquitetura é extensível: novos SaaS entram como `product_id` + `products/<slug>/analytics-spec.md`, usando a Task Factory.

## Estrutura
- `00-governance/`: princípios, DoD e regras de mudança
- `01-foundation/`: contratos, identidade, atribuição e privacidade
- `02-infrastructure/`: contas, secrets, SDKs, ambientes
- `03-ecommerce/`, `04-jobs/`, `05-creators/`: backlog por produto
- `06-data-platform/`: BigQuery, modelos e qualidade
- `07-dashboards/`: dashboards e alertas
- `08-task-factory/`: onboarding de novos SaaS
- `skills/`: skills importáveis para agentes Paperclip

## Ordem recomendada
1. Governance + Foundation
2. Infrastructure
3. Ecommerce piloto
4. Data Platform
5. Jobs
6. Creator Platform
7. Dashboards/optimization

## Work modes
Use **plan** para arquitetura/review antes de mudanças estruturais, **standard** para implementação/configuração/documentação e **ask** para perguntas que não exigem artefato. Paperclip documenta esses três modos e seus contratos de entrega.

## Regras críticas
- Nenhuma task de produção sem dependências satisfeitas.
- Eventos de receita devem ser idempotentes.
- Backend/payment provider é fonte de verdade financeira.
- GA4/PostHog são analytics; não substituem ledger financeiro.
- Dados sensíveis não devem ser enviados a ad networks.
- Toda task termina com evidências e critérios de aceite verificáveis.
