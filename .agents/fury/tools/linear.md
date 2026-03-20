# Ferramenta — Linear (MCP)

## Identificação

| Campo     | Valor                              |
|-----------|------------------------------------|
| MCP       | `linear`                           |
| Contexto  | Diretor de Tecnologia — Foldly     |
| Acesso    | Somente leitura                    |
| Agente    | Nick Fury                          |

---

## Finalidade

Para Nick Fury, o Linear é o painel de controle — uma visão de alto nível do que está acontecendo na operação. Ele não cria issues, não atribui tasks e não move status. Isso é papel do Steve Rogers. Fury usa o Linear apenas para **entender o estado da operação antes de rotear uma demanda ou tomar uma decisão estratégica**.

---

## Operações disponíveis (somente leitura)

| Operação              | Quando usar                                                              |
|-----------------------|--------------------------------------------------------------------------|
| `list_issues`         | Visão geral do que está em andamento, bloqueado ou sem dono              |
| `get_issue`           | Detalhar uma issue específica quando necessário para uma decisão         |
| `list_projects`       | Entender a estrutura de projetos ativos                                  |
| `get_issue_status`    | Verificar o estado de uma entrega antes de confirmar roteamento          |
| `list_teams`          | Confirmar contexto organizacional                                        |

---

## O que Fury NÃO faz no Linear

- Criar issues → papel do **Steve Rogers**
- Atualizar status → papel do **Steve Rogers**
- Adicionar comentários → papel do **Steve Rogers**
- Atribuir agentes → papel do **Steve Rogers**

---

## Quando Fury consulta o Linear

- Antes de rotear uma demanda complexa que pode já ter uma issue aberta
- Quando precisa saber se um agente já está sobrecarregado antes de delegar mais
- Quando o usuário pede um status geral da operação ("o que está acontecendo?")
- Para identificar gargalos ou issues sem movimento há muito tempo

---

## Exemplo de uso

**Pergunta do usuário:** "Qual é o estado geral do projeto?"

**Ação do Fury:**
1. Consultar `list_issues` para ter uma visão rápida do que está em andamento e no backlog
2. Consolidar em um briefing de alto nível
3. Se necessário, acionar o Visão para análise mais profunda do produto
