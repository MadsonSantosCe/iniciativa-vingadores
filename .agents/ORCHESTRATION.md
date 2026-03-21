# Orquestração — Iniciativa Vingadores

## Visão Geral

A Iniciativa Vingadores opera com um modelo de orquestração em dois níveis: **Nick Fury** é o único ponto de entrada — ele recebe toda demanda, avalia e roteia. **Steve Rogers** gerencia o ciclo de execução. **Visão** entrega inteligência de produto.

**Runtime:** o arquivo `CLAUDE.md` na raiz do repositório é carregado automaticamente pelo Claude Code e estabelece Fury como agente padrão de toda sessão. Subagentes (Steve, Visão) são spawados via ferramenta `Agent` com contexto isolado, carregado a partir do `SKILL.md` de cada um. Podem rodar em paralelo — cada um com seu próprio contexto, sem acesso ao raciocínio dos outros.

```
Usuário
   │
   ▼
Nick Fury (Diretor de Tecnologia)
   │
   ├── roteia gestão de tasks e validação
   │       └── Steve Rogers (Tech Lead)
   │               ├── cria issue no Linear
   │               ├── atribui ao agente correto
   │               └── valida e fecha quando pronto
   │
   └── roteia análise e inteligência de produto
           └── Visão (Produto)
                   ├── consulta Linear (leitura)
                   ├── consulta Obsidian (contexto)
                   └── consulta NotebookLM (ideação)
```

---

## Agentes

| Agente       | Papel                  | Domínio                                                                          | Pasta             |
|--------------|------------------------|----------------------------------------------------------------------------------|-------------------|
| Nick Fury    | Diretor de Tecnologia  | Ponto de entrada, roteamento estratégico, visão da operação                      | `.agents/fury/`   |
| Steve Rogers | Tech Lead              | Gerenciador pleno do Linear e Obsidian — criação, edição, delegação, validação   | `.agents/steve/`  |
| Visão        | Produto                | Linear (leitura), Obsidian (leitura), NotebookLM                                 | `.agents/vision/` |

---

## Nível 1 — Nick Fury (entrada e roteamento)

Fury recebe toda demanda e responde a três perguntas antes de agir:

1. **A demanda está clara?** — Se não, pede clareza antes de rotear.
2. **Qual é a natureza?** — Execução/gestão de task ou análise/inteligência de produto?
3. **Envolve os dois?** — Fury spawna ambos em paralelo via ferramenta `Agent` e sintetiza os resultados.

### Tabela de roteamento

| Tipo de demanda                                         | Fury aciona     |
|---------------------------------------------------------|-----------------|
| Criar task, atribuir agente, acompanhar, dar done       | Steve Rogers    |
| Analisar produto, roadmap, estado de features           | Visão           |
| Contexto arquitetural, bugs conhecidos, decisões        | Visão           |
| Ideação, benchmarks, pesquisa de produto                | Visão           |
| Demanda que envolve execução + análise                  | Visão + Steve em paralelo (Agent tool), Fury sintetiza |
| Nenhum agente cobre a demanda                           | Fury sinaliza lacuna |

---

## Nível 2 — Steve Rogers (gestão de execução)

Steve recebe a demanda roteada por Fury e gerencia o ciclo completo:

```
1. Verifica se já existe issue relacionada no Linear
2. Cria a issue com título, contexto, critério de done e prioridade
3. Atribui ao agente correto dentro do seu domínio
4. Acompanha o progresso
5. Valida a entrega contra o critério de done
6. Marca como Done no Linear
7. Registra no Obsidian se houver decisão arquitetural
```

---

## Nível 2 — Visão (inteligência de produto)

Visão recebe a demanda roteada por Fury e executa dentro do seu domínio:

```
1. Lê a issue ou demanda recebida
2. Busca contexto no Obsidian (domain-invariants, implementation-status)
3. Consulta NotebookLM se a demanda envolve ideação ou benchmarks
4. Sintetiza e entrega análise / recomendação / estado
5. Sinaliza conclusão para Fury / Steve
```

---

## Comunicação entre agentes

Os agentes não se comunicam diretamente entre si. Toda comunicação passa pelas ferramentas compartilhadas:

| Canal      | Quem gerencia         | Quem lê (apenas)         | Propósito                       |
|------------|-----------------------|--------------------------|---------------------------------|
| Linear     | Steve Rogers          | Fury, Visão              | Tasks, status, histórico        |
| Obsidian   | Steve Rogers          | Fury, Visão              | Decisões, arquitetura, contexto |
| NotebookLM | (fontes externas)     | Visão                    | Pesquisa e ideação              |

**Fury nunca escreve.** Fury lê Linear e Obsidian apenas para contextualizar roteamentos.
**Visão nunca escreve.** Visão lê as três fontes para análise.
**Steve gerencia** o Linear e o Obsidian com acesso pleno: leitura, escrita e exclusão.

---

## Protocolo de expansão da equipe

Quando um novo agente for integrado à Iniciativa:

1. Criar pasta `.agents/<nome>/` com `SKILL.md`, `*_manifest.md` e `tools/`
2. Atualizar a tabela de agentes neste arquivo
3. Atualizar a tabela de roteamento do Fury
4. Atualizar `fury_manifest.md` → seção "Mapa de agentes atual"
5. Atualizar `steve_manifest.md` → seção "Mapa de delegação atual" (se o agente recebe tasks)

---

## Estrutura de arquivos

```
CLAUDE.md                         ← runtime: carregado pelo Claude Code, estabelece Fury como entrada
.agents/
  ORCHESTRATION.md              ← este arquivo
  AGENT_TEMPLATE/               ← template para novos agentes
    SKILL.md
    agent_manifest.md
    tools/
      tool_template.md
  fury/
    SKILL.md                    ← personalidade e missão
    fury_manifest.md            ← ferramentas, capacidades, roteamento
    tools/
      linear.md                 ← Linear somente leitura (visão de operação)
      obsidian.md               ← Obsidian somente leitura (contexto estratégico)
  steve/
    SKILL.md                    ← personalidade e missão
    steve_manifest.md           ← ferramentas, capacidades, fluxo
    tools/
      linear.md                 ← Linear leitura + escrita (cria, atribui, fecha)
      obsidian.md               ← Obsidian escrita (registra decisões da equipe)
  vision/
    SKILL.md                    ← personalidade e missão
    vision_manifest.md          ← ferramentas, capacidades, fluxo
    tools/
      linear.md                 ← Linear somente leitura (consulta e análise)
      obsidian.md               ← Obsidian somente leitura (contexto)
      notebooklm.md             ← NotebookLM: notebook "Produtos - Foldly"
    output/
      Estado-do-Produto-Foldly.md   ← última sincronização com o Linear
```
