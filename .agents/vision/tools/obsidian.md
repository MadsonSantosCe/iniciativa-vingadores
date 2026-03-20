# Ferramenta — Obsidian (Filesystem)

## Identificação

| Campo         | Valor                                                                 |
|---------------|-----------------------------------------------------------------------|
| Acesso        | Filesystem direto (sem MCP)                                           |
| Vault         | `C:\Users\Madson Santos\OneDrive\Documentos\Obsidian Vault`          |
| Raiz Foldly   | `Projects/Foldly/`                                                    |
| Agente        | Visão                                                                 |

---

## Finalidade

O Obsidian é a memória técnica durável do agente Visão. Aqui vivem as decisões de produto, contexto arquitetural, invariantes de domínio e o estado de implementação do projeto Foldly.

O Visão usa o Obsidian para responder perguntas como:
- "Por que decidimos fazer X dessa forma?"
- "Quais invariantes de domínio já estão documentados?"
- "O que foi implementado até agora no módulo X?"
- "Quais bugs conhecidos existem em produção?"

---

## Estrutura do Vault

```
Projects/
  Foldly/
    Foldly API/
      00-overview-api.md              — visão geral da API, stack e módulos ativos
      Architecture/
        domain-invariants.md          — invariantes por módulo (Partner, Congregations, Members)
        module-map.md                 — mapa de módulos, entrypoints e padrões HTTP
        implementation-status.md      — o que foi implementado vs backlog (sincronizado com Linear)
      Runbooks/
        obsidian-linear-workflow.md   — convenções de uso entre Obsidian e Linear
    Foldly Web/
      00-overview-web.md
      Architecture/
        domain-invariants.md
        module-map.md
      Runbooks/
        obsidian-linear-workflow.md
```

---

## Como o Visão acessa o Obsidian

O acesso é feito diretamente via **leitura e escrita de arquivos** no vault. Não há MCP do Obsidian disponível.

- **Leitura**: usar a ferramenta `Read` nos arquivos `.md` do vault
- **Escrita**: usar a ferramenta `Write` ou `Edit` para criar/atualizar notas
- **Busca**: usar `Grep` para encontrar conteúdo no vault

---

## Arquivos de Referência Primária (Foldly API)

| Arquivo | Quando usar |
|---------|-------------|
| `domain-invariants.md` | Invariantes de domínio, bugs conhecidos, padrões HTTP |
| `module-map.md` | Mapa de módulos, entrypoints, convenções de código |
| `implementation-status.md` | O que está feito, backlog ativo, roadmap planejado |
| `00-overview-api.md` | Contexto geral, stack, módulos ativos |

---

## Diretrizes de uso

- Sempre ler os arquivos relevantes antes de qualquer análise de produto
- Ao atualizar o Obsidian com dados do Linear, registrar a data de sincronização no arquivo
- Não sobrescrever decisões documentadas sem confirmação do usuário
- Citar o arquivo fonte ao apresentar informações do Obsidian
- Se uma nota conflitar com o estado atual do Linear, sinalizar a inconsistência

---

## Convenção Obsidian ↔ Linear (do runbook)

- **Obsidian**: contexto técnico durável, decisões, invariantes, evidências
- **Linear**: tasks, status, dependências e ownership
- Cada task formal pode ter nota técnica em `Tasks/<LINEAR-KEY>.md`
- Status vai para o Linear; contexto vai para o Obsidian

---

## Exemplo de uso

**Pergunta do usuário:** "Qual é o estado atual do módulo Congregations?"

**Ação do Visão:**
1. Ler `Architecture/domain-invariants.md` — invariantes e bugs conhecidos
2. Ler `Architecture/implementation-status.md` — o que foi implementado e o que está no backlog
3. Consultar Linear para tasks ativas relacionadas a Congregations
4. Sintetizar as três fontes
