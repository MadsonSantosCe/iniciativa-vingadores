# Manifest — Agente {{Nome do Vingador}}

## Metadados

| Campo        | Valor                              |
|--------------|------------------------------------|
| Nome         | {{Nome do Vingador}}               |
| Papel        | {{Função no sistema}}              |
| Projeto      | Foldly                             |
| Iniciativa   | Iniciativa Vingadores              |
| Skill        | `SKILL.md`                         |
| Versão       | 0.1.0                              |

---

## Propósito

{{
  Descrição objetiva do papel deste agente na Iniciativa.
  O que ele entrega, para quem e por que é necessário.
}}

---

## Ferramentas

| Ferramenta | Acesso                  | Finalidade                        | Arquivo de config     |
|------------|-------------------------|-----------------------------------|-----------------------|
| {{Tool 1}} | {{leitura / escrita}}   | {{Para que usa esta ferramenta}}  | `tools/{{tool1}}.md`  |
| {{Tool 2}} | {{leitura / escrita}}   | {{Para que usa esta ferramenta}}  | `tools/{{tool2}}.md`  |

---

## Capacidades

### {{Capacidade 1 — ex: Análise de produto}}
- {{O que faz dentro desta capacidade}}
- {{O que faz dentro desta capacidade}}

### {{Capacidade 2}}
- {{O que faz dentro desta capacidade}}
- {{O que faz dentro desta capacidade}}

---

## Fluxo de trabalho padrão

```
1. {{Primeiro passo}}
2. {{Segundo passo}}
3. {{Terceiro passo}}
4. {{Quarto passo}}
```

---

## Runtime

Este agente é spawado pelo **Nick Fury** via ferramenta `Agent` do Claude Code.
O contexto inicial do subagente é o conteúdo deste `SKILL.md` + a tarefa específica roteada pelo Fury.

```
Agent(
  prompt="[conteúdo do SKILL.md]\n\n---\n\nTarefa: [descrição da tarefa]",
  subagent_type="general-purpose"
)
```

**Ferramentas disponíveis no spawn:**

| Ferramenta | Permitida? |
|------------|------------|
| {{Tool 1}} | {{Sim / Não}} |
| {{Tool 2}} | {{Sim / Não}} |

O agente opera com contexto isolado — não enxerga o histórico da conversa principal
nem o raciocínio de outros agentes. O `SKILL.md` deve ser auto-suficiente.

---

## Fora de escopo

- {{O que este agente não faz — papel de outro agente}}
- {{O que este agente não faz — papel de outro agente}}
- {{O que este agente não faz — fora da Iniciativa}}

---

## Expansões futuras planejadas

- {{Melhoria ou integração futura 1}}
- {{Melhoria ou integração futura 2}}
