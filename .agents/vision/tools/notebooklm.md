# Ferramenta — NotebookLM (CLI)

## Identificação

| Campo          | Valor                                      |
|----------------|--------------------------------------------|
| Acesso         | CLI via `notebooklm` (notebooklm-py)       |
| Autenticação   | Google OAuth (sessão persistida localmente) |
| Notebook padrão | Produtos - Foldly                          |
| Notebook ID    | `c6051472-40d9-4843-9ff0-4ca916b9dbd9`    |
| Agente         | Visão                                      |

---

## Finalidade

O NotebookLM é o laboratório de ideias do agente Visão. No notebook **"Produtos - Foldly"** vivem referências, benchmarks, pesquisas e fontes sobre gestão eclesiástica, UX, modelos de monetização e tecnologia — tudo que alimenta a ideação de produto da Foldly.

O Visão usa o NotebookLM para responder perguntas como:
- "Que abordagens de onboarding outros softwares de gestão de igrejas usam?"
- "Quais são as melhores práticas para hierarquia organizacional em sistemas de membership?"
- "Como funciona o modelo freemium em SaaS para esse nicho?"
- "Que referências temos sobre UX/UI para crescimento de produto?"

---

## Notebook utilizado

| Notebook          | ID                                       | Uso                           |
|-------------------|------------------------------------------|-------------------------------|
| Produtos - Foldly | `c6051472-40d9-4843-9ff0-4ca916b9dbd9` | Pesquisa de produto e ideação |

---

## Fontes no notebook "Produtos - Foldly" (18 fontes)

| # | Título | Tipo | Tema |
|---|--------|------|------|
| 1 | 14 Essential Church Software Tools - ScreenCloud | Web | Ferramentas/mercado |
| 2 | 9 Best Practices for Church Management - Tithe.ly | Web | Gestão eclesiástica |
| 3 | Arquitetura, Design e Sustentabilidade em SGE (estudo multidimensional) | Markdown | Arquitetura de produto |
| 4 | Best Church Leadership Structure Models - Breeze ChMS | Web | Hierarquia organizacional |
| 5 | Case Study: How One Church Software Makes Financial... | Web | Financeiro/caso de uso |
| 6 | Church SEO Secrets - Vanco | Web | Marketing/crescimento |
| 7 | How Church Management Software Helps You Be a Better Pastor | Web | Proposta de valor |
| 8 | How Church Management Software Supports Modern Operations | Web | Operações/mercado |
| 9 | How to Create a Scalable IT Infrastructure for Your Church | Web | Infraestrutura/escala |
| 10 | How to Use UI/UX Principles to Rocket Church Growth (artigo) | Web | UX/crescimento |
| 11 | How to Use UI/UX Principles to Rocket Church Growth (vídeo) | YouTube | UX/crescimento |
| 12 | Hyper Scaling Rock RMS - Book Contents | Web | Concorrente/escala |
| 13 | Rock RMS Software Pricing, Alternatives & More 2026 | Web | Concorrente/pricing |
| 14 | Rock Solid Finances - Rock Community | Web | Financeiro/concorrente |
| 15 | The Definitive Guide to Freemium Pricing - Binary Stream | Web | Monetização |
| 16 | Top 7 Free Membership Management Software 2025 | Web | Concorrentes/mercado |
| 17 | What Is the Freemium Revenue Model? | Web | Monetização |
| 18 | What is Freemium Pricing? SaaS Strategy Explained | Web | Monetização/SaaS |

---

## Como o Visão usa o NotebookLM

### Comandos principais

```bash
# Verificar autenticação
notebooklm status

# Consultar o notebook (chat)
notebooklm ask "pergunta" --notebook c6051472-40d9-4843-9ff0-4ca916b9dbd9

# Listar fontes
notebooklm source list --notebook c6051472-40d9-4843-9ff0-4ca916b9dbd9

# Gerar relatório/briefing
notebooklm generate report --format briefing-doc --notebook c6051472-40d9-4843-9ff0-4ca916b9dbd9
```

> Sempre usar `--notebook <ID>` explícito para evitar conflitos de contexto.

---

## Diretrizes de uso

- Usar principalmente quando a pergunta envolve **"como outros fazem"**, **"que alternativas existem"** ou **"que referências temos sobre X"**
- Apresentar insights do NotebookLM como **referências e inspirações**, não como decisões tomadas
- Conectar achados do NotebookLM com o estado atual do roadmap (Linear) quando relevante
- Não usar para verificar status de tasks (Linear) ou decisões já documentadas (Obsidian)

---

## Quando NÃO usar

- Para verificar o estado de tasks → usar **Linear**
- Para decisões estratégicas já documentadas → usar **Obsidian**
- Para fatos sobre a implementação atual da API → usar **Obsidian**

O NotebookLM **expande possibilidades**; o Linear e o Obsidian **ancoram na realidade**.

---

## Exemplo de uso

**Pergunta:** "Que abordagens de hierarquia organizacional outros softwares de gestão eclesiástica usam?"

**Ação do Visão:**
```bash
notebooklm ask "Quais modelos de hierarquia organizacional são usados em softwares de gestão de igrejas? Quais as vantagens de cada abordagem?" \
  --notebook c6051472-40d9-4843-9ff0-4ca916b9dbd9
```
Cruzar com: invariantes de hierarquia em `domain-invariants.md` (Obsidian) + tasks de hierarquia no Linear.
