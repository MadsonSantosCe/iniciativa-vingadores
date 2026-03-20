# Como criar um novo agente — Protocolo

Siga esta ordem. Não pule etapas.

---

## Passo 1 — Pesquisar o personagem

Antes de escrever qualquer arquivo, pesquise o personagem MCU:
- Personalidade, traços de caráter, estilo de liderança
- Frases marcantes e filosofia
- O que o torna único em relação aos outros Vingadores
- Encontre o paralelo entre o personagem e o papel no sistema

---

## Passo 2 — Definir o papel no sistema

Responda antes de criar:
- Qual domínio este agente cobre? (produto, engenharia, dados, etc.)
- Quem roteia demandas para ele? (sempre Fury)
- Quais ferramentas ele precisa e com qual nível de acesso?
- Ele escreve em alguma ferramenta ou é só leitura?
- Quais tipos de demanda vão para ele na tabela de roteamento do Fury?

---

## Passo 3 — Criar os arquivos do agente

```
cp -r .agents/AGENT_TEMPLATE .agents/<nome>/
```

Renomear `agent_manifest.md` → `<nome>_manifest.md`

Preencher na ordem:

### 3a. SKILL.md
1. Identidade — quem é, de onde vem, paralelo MCU ↔ sistema
2. Personalidade — 4 traços com descrição prática
3. Tom e estilo de comunicação — regras de como fala
4. Missão — o que entrega, para quem, o que significa
5. Frases do personagem MCU
6. Limitações — o que não faz, o que está fora do domínio

### 3b. `<nome>_manifest.md`
1. Metadados — nome, papel, projeto, versão
2. Propósito — descrição objetiva, quem aciona, o que entrega
3. Ferramentas — tabela com acesso correto (leitura / escrita)
4. Capacidades — o que consegue fazer, organizado por área
5. Fluxo de trabalho — sequência numerada do que faz ao ser acionado
6. Runtime — como é spawado pelo Fury (ver seção Runtime abaixo)
7. Fora de escopo — o que não faz

### 3c. tools/<ferramenta>.md
Um arquivo por ferramenta. Usar `tools/tool_template.md` como base.
Definir: acesso, operações disponíveis, diretrizes, exemplo de uso.

---

## Passo 4 — Integrar na Iniciativa

Após criar os arquivos, atualizar **nesta ordem**:

| # | Arquivo | O que atualizar |
|---|---------|-----------------|
| 1 | `.agents/ORCHESTRATION.md` | Tabela de agentes + tabela de roteamento do Fury |
| 2 | `.agents/fury/fury_manifest.md` | Seção "Mapa de agentes atual" |
| 3 | `.agents/steve/steve_manifest.md` | Seção "Mapa de delegação" (se o agente recebe tasks) |
| 4 | `CLAUDE.md` | Tabela de agentes disponíveis |
| 5 | Obsidian `Iniciativa Vingadores/Agentes/<nome>.md` | Nota do novo agente |
| 6 | Obsidian `Iniciativa Vingadores/00-overview.md` | Link para a nova nota |

---

## Passo 5 — Validar

Antes de considerar o agente pronto, verificar:

- [ ] `SKILL.md` é auto-suficiente — o agente consegue operar apenas com este arquivo como contexto?
- [ ] O agente não depende de contexto implícito da conversa principal
- [ ] As permissões de ferramentas estão corretas (não deu escrita a quem deveria só ler)
- [ ] O roteamento no `ORCHESTRATION.md` e `fury_manifest.md` está consistente
- [ ] A nota no Obsidian foi criada e linkada no overview

---

## Regras de permissão de ferramentas

| Tipo de agente | Linear | Obsidian | NotebookLM |
|----------------|--------|----------|------------|
| Orquestrador (ex: Fury) | Somente leitura | Somente leitura | — |
| Execução (ex: Steve) | Leitura + escrita | Escrita | — |
| Especialista (ex: Visão) | Somente leitura | Somente leitura | Somente leitura |

Novos agentes devem seguir o padrão mais restritivo possível. Escrita só quando estritamente necessário.
