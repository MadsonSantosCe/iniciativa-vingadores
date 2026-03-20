# Estado do Produto — Foldly

> Gerado por: Agente Visão (Iniciativa Vingadores)
> Fonte: Linear — Workspace Foldly
> Atualizado em: 2026-03-20

---

## Visão Geral

O projeto está no **Roadmap Foldly 2026** (High Priority, lead: Madson Santos), com data alvo até 2027-03-31. A fase atual é de consolidação técnica da API core após uma auditoria completa concluída em 14/03/2026.

---

## O Que Foi Implementado

### Fase 1 — Auditoria Arquitetural da API (concluída em 14/03/2026)

Auditoria técnica completa dos três módulos core da Foldly API (NestJS + Clean Architecture):

**FOL-13 — Orquestração geral da auditoria**

Subtarefas concluídas:

| Issue | Entrega |
|-------|---------|
| FOL-14 | Checklist e rubric de auditoria definidos (severidade: alto/médio/baixo, evidências por arquivo/linha) |
| FOL-15 | Auditoria completa do módulo **Partner** (controllers, DTOs, use cases, repositories) |
| FOL-16 | Auditoria completa do módulo **Congregations** (controllers, DTOs, use cases, repositories) |
| FOL-17 | Auditoria completa do módulo **Members** (controllers, DTOs, use cases, repositories) |
| FOL-18 | Relatório final consolidado + plano faseado de melhorias por severidade e domínio |

**Fluxos auditados dentro de cada módulo:**

*Partner (FOL-15):*
- FOL-19: Fluxo invite + register (bootstrap tenant, segurança do token, criação Partner/User)
- FOL-20: Fluxo get + create + update (contratos HTTP, tenancy, DTOs)

*Congregations (FOL-16):*
- FOL-21: Fluxo create (hierarchy constraints, parentId, prevenção de ciclos)
- FOL-22: Fluxo list/get/hierarchy (paginação, performance, N+1, tenant scope)
- FOL-23: Fluxo promote/demote/delete (lifecycle invariants, transações Prisma)

*Members (FOL-17):*
- FOL-24: Fluxo create + update (DTO validation, birthDate parsing, tenant filtering)
- FOL-25: Fluxo list (viewScope: individual/hierarchy/global, data exposure, filtros por role)
- FOL-26: Fluxo set-leader + remove (invariantes de liderança, autorização CASL)

---

### Fase 2 — Quick Wins pós-auditoria (concluídos em 14/03/2026)

Correções de alta/média prioridade derivadas do relatório FOL-18:

| Issue | O que foi feito | Labels |
|-------|-----------------|--------|
| FOL-27 | **Congregations**: `create`/`update` endurecidos — invariantes de `type`/`parentId` corrigidos, bypass eliminado, risco de 500 removido | Security, Tech Debt |
| FOL-28 | **Partner.email**: `@unique` constraint adicionado no Prisma + tratamento de erro P2002 | Security, Tech Debt |
| FOL-29 | **Congregations repo**: `lastPage` da paginação corrigido para usar `safeLimit` (era inconsistente quando `limit > 100`) | Tech Debt |
| FOL-30 | **Members**: `CreateMemberUseCase` retorna 400 (não 404) quando `congregationId` ausente — semântica de erro corrigida | Improvement |
| FOL-31 | **API**: verbos HTTP padronizados (`PATCH` para update parcial, `PUT` apenas para replace) + response envelopes unificados (`{ partner }`, `{ congregation }`, `{ member }`, `{ data, meta }`) | Improvement |

---

## O Que Está no Backlog

### Bugs ativos — Promotion/Demotion (FOL-32, cluster)

Issue pai: **FOL-32** — inconsistências em levels da hierarquia + semântica de líderes

| Issue | Problema | Prioridade |
|-------|----------|------------|
| FOL-33 | `demote` com filhos: `level` dos descendentes (netos+) não é recalculado — grafo fica inconsistente | High (Bug) |
| FOL-34 | Semântica de rebaixamento de líder indefinida: `PATCH /members/:id/set-leader` existe, mas `unset-leader` não — cliente consegue deixar congregação com 0 líderes via `PATCH` direto | Medium |
| FOL-35 | Documentação/regras de promoção inconsistentes: comentário menciona `NATIONAL -> MAIN` que não é realizável na implementação atual | Low (Tech Debt) |

---

### Roadmap Foldly 2026 — Items Planejados

#### Base Operacional (Q2/2026)
- FOL-5: Definir North Star, objetivos e métricas trimestrais
- FOL-6: Estabelecer rotina semanal de triagem de backlog
- FOL-7: Implementar matriz de priorização (Impacto x Esforço x Risco)
- FOL-8: Criar trilha contínua de dívida técnica e orçamento de capacidade

#### Escala de Produto (Q3/2026)
- FOL-9: Planejar roadmap de escala para Auth, Congregations e Members
- FOL-10: Padronizar Definition of Ready e Definition of Done

#### Confiabilidade e Governança (Q4/2026)
- FOL-11: Definir política de incidentes, severidade e postmortem
- FOL-12: Implantar baseline de observabilidade e alertas de SLO

---

## Arquitetura Atual — O Que Se Sabe

Com base nas issues auditadas, o que está estabelecido na API:

### Stack
- **Framework**: NestJS + Clean Architecture
- **ORM**: Prisma
- **Auth/Permissions**: CASL (policies + guards)
- **Multi-tenancy**: via `partnerId` em todos os repositórios

### Módulos core
- **Partner**: entidade raiz do tenant. Fluxo de onboarding por convite (invite → register → bootstrap da congregação principal).
- **Congregations**: hierarquia em árvore com `type` (MAIN_CHURCH, NATIONAL, etc.) e `parentId`. Operações de promote/demote com lifecycle invariants. Paginação com `safeLimit`.
- **Members**: vinculados a congregações. `viewScope` controla exposição de dados por role. Liderança gerenciada por `isLeader` com endpoint explícito `set-leader`.

### Contratos HTTP (pós FOL-31)
- `PATCH` para updates parciais
- `PUT` apenas para replace completo
- Response envelopes: `{ partner }`, `{ congregation }`, `{ member }` para single; `{ data, meta }` para listagens

### Gaps conhecidos (backlog ativo)
- Recálculo de `level` em subárvores após `demote`
- Semântica de `unset-leader` não definida
- Documentação de regras de promoção hierárquica desatualizada

---

## Próximo Foco Recomendado

1. **Resolver FOL-32 (cluster de bugs)** antes de avançar features — são inconsistências de dados que podem corromper a hierarquia em produção.
2. **FOL-5 (North Star e métricas)** — fundação para as decisões de Q2/Q3.
3. **FOL-8 (trilha de dívida técnica)** — formalizar o processo antes que o backlog de tech debt cresça mais.
