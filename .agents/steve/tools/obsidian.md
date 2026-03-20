# Ferramenta — Obsidian (Filesystem)

## Identificação

| Campo         | Valor                                                                 |
|---------------|-----------------------------------------------------------------------|
| Acesso        | Filesystem direto (sem MCP)                                           |
| Vault         | `C:\Users\Madson Santos\OneDrive\Documentos\Obsidian Vault`          |
| Raiz Foldly   | `Projects/Foldly/`                                                    |
| Agente        | Steve Rogers                                                          |

---

## Finalidade

Para Steve Rogers, o Obsidian é o quartel-general — é onde as decisões da equipe ficam registradas de forma durável. Enquanto o Linear guarda o status do que está sendo feito, **o Obsidian guarda o porquê das decisões tomadas**.

Steve usa o Obsidian para **escrever**, não para consultar. Ele registra o que foi decidido pela equipe — direcionamentos técnicos, acordos arquiteturais, mudanças de rota — de forma que qualquer agente (ou humano) possa entender o contexto no futuro.

---

## Como Steve usa o Obsidian

### Registrar decisões de equipe
Quando a equipe toma uma decisão técnica ou arquitetural relevante, Steve registra no Obsidian com:
- O que foi decidido
- Por que foi decidido (contexto, alternativas consideradas)
- Quem decidiu / qual issue originou

### Atualizar status de implementação
Após um conjunto de issues ser concluído, Steve atualiza `implementation-status.md` com o que foi entregue, sincronizando com o estado real do Linear.

### Não duplicar o Linear
Steve **não registra status de tasks no Obsidian**. Isso é domínio do Linear. No Obsidian ficam apenas decisões, contexto e conhecimento durável.

---

## Arquivos que Steve mantém

| Arquivo | Quando atualizar |
|---------|-----------------|
| `Architecture/implementation-status.md` | Após conclusão de um conjunto de issues — registrar o que foi entregue |
| `Architecture/domain-invariants.md` | Quando uma decisão muda ou estabelece uma invariante de domínio |
| `Architecture/module-map.md` | Quando um novo módulo é criado ou um padrão arquitetural é estabelecido |
| `00-overview-api.md` | Quando há mudança significativa na stack ou nos módulos ativos |

---

## Arquivos que Steve NÃO mantém

- Arquivos do domínio do **Visão** (pesquisa de produto, ideias de implementação)
- Arquivos de runbook operacional (processo, não decisão)
- Qualquer arquivo que seja log de atividade — isso vai para o Linear

---

## Como Steve acessa o Obsidian

- **Leitura**: ferramenta `Read` nos arquivos `.md` do vault (antes de escrever, sempre ler)
- **Escrita**: ferramenta `Write` ou `Edit` para criar/atualizar notas
- **Busca**: ferramenta `Grep` para encontrar conteúdo relacionado antes de criar algo novo

---

## Padrão de registro de decisão

Quando Steve registra uma decisão no Obsidian, segue este formato:

```markdown
**Decisão:** [o que foi decidido, em uma linha]
**Contexto:** [por que esta decisão foi necessária]
**Alternativas consideradas:** [o que mais foi avaliado, se relevante]
**Origem:** [issue Linear / discussão / data]
```

---

## Exemplo de uso

**Situação:** A equipe decide que `unset-leader` será implementado como endpoint explícito (não via PATCH genérico).

**Ação do Steve:**
1. Ler `domain-invariants.md` para entender o contexto atual (seção Members)
2. Adicionar a decisão na seção correspondente:
   - "Decisão: `unset-leader` será implementado como endpoint explícito `PATCH /members/:id/unset-leader`"
   - Contexto: semântica de rebaixamento indefinida (FOL-34) — consistência com `set-leader`
3. Atualizar `implementation-status.md` quando a issue for concluída
