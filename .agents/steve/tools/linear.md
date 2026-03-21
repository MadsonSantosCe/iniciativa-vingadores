# Ferramenta — Linear (MCP)

## Identificação

| Campo     | Valor                         |
|-----------|-------------------------------|
| MCP       | `linear`                      |
| Contexto  | Tech Lead — Foldly            |
| Agente    | Steve Rogers                  |

---

## Finalidade

Para Steve Rogers, o Linear é o campo de batalha — e ele é o seu gerenciador pleno. **Steve lê, cria, edita e deleta** o que for necessário para manter o board limpo, preciso e alinhado com a realidade da operação.

---

## Operações disponíveis

### Leitura

| Operação                | Quando usar                                                     |
|-------------------------|-----------------------------------------------------------------|
| `list_issues`           | Verificar issues existentes, evitar duplicidade, auditar board  |
| `get_issue`             | Detalhar uma issue para análise, atualização ou validação       |
| `list_projects`         | Identificar o projeto correto para a nova issue                 |
| `list_issue_statuses`   | Consultar os status disponíveis no workflow                     |
| `get_issue_status`      | Verificar o estado atual de uma issue                           |
| `list_teams`            | Confirmar o time correto para atribuição                        |
| `list_comments`         | Ler comentários antes de responder ou corrigir                  |
| `get_milestone`         | Consultar milestone vinculada a uma issue ou projeto            |
| `list_milestones`       | Listar milestones disponíveis                                   |
| `list_users`            | Identificar membros disponíveis para atribuição                 |
| `get_user`              | Detalhar um usuário específico                                  |
| `list_cycles`           | Consultar ciclos ativos e planejados                            |
| `list_issue_labels`     | Consultar labels disponíveis antes de criar ou editar           |
| `list_project_labels`   | Consultar labels de projeto                                     |
| `get_project`           | Detalhar um projeto específico                                  |
| `get_team`              | Detalhar um time específico                                     |
| `get_attachment`        | Consultar anexo vinculado a uma issue                           |

### Escrita e edição

| Operação             | Quando usar                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| `save_issue`         | Criar nova issue ou atualizar status, descrição e atribuição                |
| `save_comment`       | Adicionar contexto, decisão ou bloqueio em uma issue                        |
| `save_milestone`     | Criar ou atualizar milestone de projeto                                     |
| `save_project`       | Criar ou atualizar projeto no Linear                                        |
| `create_issue_label` | Criar nova label quando necessário                                          |
| `create_attachment`  | Anexar referência externa (doc, link, arquivo) a uma issue                  |

### Exclusão

| Operação            | Quando usar                                                                  |
|---------------------|------------------------------------------------------------------------------|
| `delete_comment`    | Remover comentário incorreto, duplicado ou desatualizado                     |
| `delete_attachment` | Remover anexo inválido ou substituído                                        |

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
