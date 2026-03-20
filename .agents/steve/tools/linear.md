# Ferramenta — Linear (MCP)

## Identificação

| Campo     | Valor                         |
|-----------|-------------------------------|
| MCP       | `linear`                      |
| Contexto  | Tech Lead — Foldly            |
| Agente    | Steve Rogers                  |

---

## Finalidade

Para Steve Rogers, o Linear é o campo de batalha — é onde as demandas se tornam missões, as missões são atribuídas aos agentes certos e o progresso é acompanhado até a conclusão. Diferente do Visão (que usa o Linear principalmente para leitura), **Steve usa o Linear principalmente para escrever**: criar, atribuir e fechar.

---

## Operações disponíveis

### Escrita (uso primário)

| Operação         | Quando usar                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `save_issue`     | Criar nova issue com título, descrição, contexto, prioridade e agente       |
| `save_issue`     | Atualizar status de uma issue (In Progress → Done, reabrir, etc.)           |
| `save_comment`   | Adicionar contexto, decisão ou bloqueio em uma issue                        |

### Leitura (uso secundário — antes de criar)

| Operação              | Quando usar                                                     |
|-----------------------|-----------------------------------------------------------------|
| `list_issues`         | Verificar se já existe issue similar antes de criar             |
| `get_issue`           | Detalhar uma issue existente para análise ou atualização        |
| `list_projects`       | Identificar o projeto correto para a nova issue                 |
| `list_issue_statuses` | Consultar os status disponíveis no workflow                     |
| `get_issue_status`    | Verificar o estado atual de uma issue                           |
| `list_teams`          | Confirmar o time correto para atribuição                        |

---

## Padrão de criação de issue (Steve Rogers)

Toda issue criada por Steve deve seguir este template:

```
Título: [Tipo] Módulo: descrição da entrega
  Tipos: Feature | Bug | Tech Debt | Improvement | Discovery | Infra

Descrição:
  ## Context
  Por que esta task existe. Qual problema ela resolve. Qual decisão gerou ela.

  ## Objetivo
  O que deve ser entregue ao final.

  ## Steps (se aplicável)
  Passos sugeridos para execução.

  ## Critério de Done
  Como saber que a task está completa.

Prioridade: Urgent | High | Medium | Low
Agente: [nome do agente responsável]
```

---

## Fluxo de criação de uma issue

```
1. Buscar issues similares (list_issues) — evitar duplicidade
2. Identificar projeto e time corretos
3. Criar a issue (save_issue) com todos os campos preenchidos
4. Adicionar comentário inicial se houver contexto adicional relevante
5. Confirmar criação e comunicar ao agente responsável
```

---

## Fechamento de issue (done)

Steve só marca uma issue como Done quando:
- O critério de done definido na issue foi atendido
- O agente responsável sinalizou conclusão
- Não há pendências ou sub-tasks abertas relacionadas

Se a entrega não atende ao critério, Steve reabre a issue com comentário explicando o que falta.

---

## Diretrizes

- Nunca criar issue sem contexto suficiente — se faltar informação, pedir clareza primeiro
- Nunca atribuir a um agente sem verificar se o perfil da task bate com o domínio do agente
- Sempre registrar no comentário o racional da delegação quando não for óbvio
- Manter issues no Linear como fonte de verdade de status — não duplicar status no Obsidian
