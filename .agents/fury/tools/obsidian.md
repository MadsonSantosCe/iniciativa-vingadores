# Ferramenta — Obsidian (Filesystem)

## Identificação

| Campo         | Valor                                                                 |
|---------------|-----------------------------------------------------------------------|
| Acesso        | Filesystem direto (sem MCP)                                           |
| Vault         | `C:\Users\Madson Santos\OneDrive\Documentos\Obsidian Vault`          |
| Raiz Foldly   | `Projects/Foldly/`                                                    |
| Acesso        | Somente leitura                                                       |
| Agente        | Nick Fury                                                             |

---

## Finalidade

Para Nick Fury, o Obsidian é a memória da operação — onde estão registradas as decisões estratégicas, os invariantes de domínio e o histórico do que foi construído e por quê. Fury lê o Obsidian para ter contexto antes de rotear demandas complexas ou tomar decisões que afetam a direção técnica.

Fury **não escreve no Obsidian**. Registrar decisões é papel do Steve Rogers.

---

## Quando Fury consulta o Obsidian

- Antes de rotear uma demanda que envolve decisões arquiteturais já tomadas
- Quando precisa entender o contexto histórico de um módulo ou domínio
- Para verificar se uma demanda conflita com algo já decidido pela equipe
- Quando o usuário faz uma pergunta estratégica sobre a direção do projeto

---

## Arquivos de referência

| Arquivo | O que contém |
|---------|-------------|
| `Architecture/domain-invariants.md` | Regras de domínio, bugs conhecidos, padrões HTTP |
| `Architecture/module-map.md` | Mapa de módulos, stack, convenções |
| `Architecture/implementation-status.md` | O que foi entregue, backlog ativo, roadmap |
| `00-overview-api.md` | Visão geral da API e contexto base |

---

## O que Fury NÃO faz no Obsidian

- Criar ou atualizar notas → papel do **Steve Rogers**
- Análise profunda de domínio → papel do **Visão**

---

## Exemplo de uso

**Demanda:** "Preciso implementar algo que muda a hierarquia de congregações."

**Ação do Fury:**
1. Ler `domain-invariants.md` — verificar invariantes existentes sobre Congregations
2. Ler `implementation-status.md` — verificar se há issues relacionadas abertas
3. Com contexto em mãos: rotear para Steve (criar a issue) e para Visão (analisar impacto no produto)
