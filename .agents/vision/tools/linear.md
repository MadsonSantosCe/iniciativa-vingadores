# Ferramenta — Linear (MCP)

## Identificação

| Campo         | Valor                    |
|---------------|--------------------------|
| MCP           | `linear`                 |
| Contexto      | Produto — Foldly         |
| Agente        | Visão                    |

---

## Finalidade

O Linear é a ferramenta de execução do agente Visão. Aqui vivem as tasks, ciclos, projetos e status do roadmap de produto da Foldly.

O Visão usa o Linear para responder perguntas como:
- "O que está sendo trabalhado agora no produto?"
- "Quais tasks estão bloqueadas?"
- "O que está planejado para o próximo ciclo?"
- "Qual o estado desta feature específica?"

---

## Operações disponíveis

### Leitura (uso primário)

| Operação             | Quando usar                                                    |
|----------------------|----------------------------------------------------------------|
| `list_issues`        | Visão geral de tasks por projeto, ciclo ou status             |
| `get_issue`          | Detalhes de uma task específica                               |
| `get_issue_status`   | Verificar status atual de uma issue                           |
| `list_projects`      | Listar projetos ativos                                        |
| `get_project`        | Detalhes de um projeto específico                             |
| `list_cycles`        | Listar ciclos (sprints) ativos ou passados                    |
| `list_teams`         | Listar times disponíveis                                      |
| `list_comments`      | Ver comentários e discussões em uma issue                     |
| `get_milestone`      | Consultar milestones do projeto                               |

### Escrita (uso secundário — com cautela)

| Operação         | Quando usar                                                       |
|------------------|-------------------------------------------------------------------|
| `save_issue`     | Criar ou atualizar uma issue a pedido explícito do usuário        |
| `save_comment`   | Adicionar comentário em uma issue a pedido explícito do usuário   |

> **Nota:** Operações de escrita só devem ser executadas com confirmação explícita do usuário. O Visão não cria ou modifica tasks de forma autônoma.

---

## Diretrizes de uso

- Sempre filtrar issues pelo projeto Foldly ao fazer buscas gerais
- Ao apresentar listas de tasks, incluir: título, status, responsável (se houver) e prioridade
- Sinalizar claramente quando uma task está bloqueada ou sem atualizações recentes
- Cruzar dados do Linear com contexto do Obsidian quando necessário para análise completa

---

## Exemplo de uso

**Pergunta do usuário:** "Quais features estão em progresso no produto agora?"

**Ação do Visão:**
1. Chamar `list_issues` filtrando por status "In Progress" no projeto Foldly
2. Para cada issue relevante, verificar se há contexto relacionado no Obsidian
3. Apresentar síntese organizada por prioridade
