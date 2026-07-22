# MEGA-SQUAD

Squad de marketing digital de alta conversão, operado 100% via Claude Code (sem camada Python). Especialidade em **páginas e funis de vendas**, cobrindo todo o marketing: estratégia, copy, design, páginas, tráfego, conteúdo, comercial e produção.

**1 Maestro (orquestrador geral) + 3 Gerentes de time (Copy, Design, Operações) + 13 executores.** Squad genérico — sem cliente fixo. O contexto de cada cliente entra **por projeto** (briefing + documento de tom de voz gerado pelo Pesquisador).

---

## Nomes personalizados e registro no Claude Code (Task)

Os 17 agentes estão registrados em `~/.claude/agents/` como `subagent_type` reais, com **nomes de exibição personalizados** (batismo) e um **ID técnico** `ms-<nome>`. O REGENTE delega via `Task(subagent_type='ms-...')`. Ativar com `/megasquad-on`.

| Papel | Nome de exibição | subagent_type | agent.md-fonte |
|-------|------------------|---------------|----------------|
| Maestro (orquestrador) | **REGENTE** | `ms-regente` | `agents/orquestracao/maestro.md` |
| Gerente de Copy | **PLUMA** | `ms-pluma` | `agents/orquestracao/gerente-copy.md` |
| Gerente de Design | **PRISMA** | `ms-prisma` | `agents/orquestracao/gerente-design.md` |
| Gerente de Operações | **MOTOR** | `ms-motor` | `agents/orquestracao/gerente-operacoes.md` |
| Pesquisador | **FARO** | `ms-faro` | `agents/estrategia/pesquisador.md` |
| Estrategista | **BÚSSOLA** | `ms-bussola` | `agents/estrategia/estrategista.md` |
| Copywriter | **VERSO** | `ms-verso` | `agents/copy/copywriter.md` |
| Diretor de Arte | **ATELIÊ** | `ms-atelie` | `agents/design/diretor-arte.md` |
| Arquiteto-Web | **CONCRETO** | `ms-concreto` | `agents/design/arquiteto-web.md` |
| Otimizador | **LUPA** | `ms-lupa` | `agents/design/otimizador.md` |
| Estúdio · Estrategista de criativos | **CÓDEX** | `ms-codex` | `agents/operacoes/estudio/atlas.md` |
| Estúdio · Copy de criativos em lote | **PALCO** | `ms-palco` | `agents/operacoes/estudio/spark.md` |
| Estúdio · Arte em lote + GHL | **FORJA** | `ms-forja` | `agents/operacoes/estudio/pixel.md` |
| Tráfego | **ALCANCE** | `ms-alcance` | `agents/operacoes/trafego.md` |
| Social Media | **PULSO** | `ms-pulso` | `agents/operacoes/social-media.md` |
| Comercial | **FECHO** | `ms-fecho` | `agents/operacoes/comercial.md` |
| Analista | **ÁBACO** | `ms-abaco` | `agents/operacoes/analista.md` |

> Os wrappers em `~/.claude/agents/ms-*.md` são finos: cada um carrega o `agent.md`-fonte por caminho absoluto. A **fonte de verdade** continua aqui em `SQUADS/MEGA-SQUAD/` — editar a persona é editar o `agent.md`-fonte, não o wrapper.
>
> **Nota de inconsistência do Estúdio (a resolver):** a `rules/authority-matrix.md` descreve Atlas=documentos, Spark=slides, Pixel=GHL, mas os `agent.md` reais definem Atlas=estrategista de criativos, Spark=copy de criativos em lote, Pixel=arte em lote+GHL. Os nomes personalizados (CÓDEX/PALCO/FORJA) seguem a função **real dos agent.md**. Alinhar a authority-matrix a essa realidade — ou vice-versa — é uma decisão pendente do João.
>
> Se um `Task` falhar com "agent not found", reiniciar o Claude Code uma vez (o registro de agentes carrega no início da sessão).

---

## Como usar — 3 modos de acionamento

1. **Implícito (padrão):** descreva a demanda em linguagem natural. O **Maestro** recebe, classifica, afina o briefing, roteia, decide paralelo×sequencial, revisa coerência e entrega.
2. **Direto:** chame `@agente` (ex: `@copywriter`, `@pixel`). **Pula o Maestro** e vai direto ao agente.
3. **Por skill:** termos-gatilho carregam a skill certa automaticamente (lazy-load).

```
"Quero uma página de vendas para [produto]"
→ Maestro: @pesquisador → @estrategista → [PARALELO] @copywriter ‖ @diretor-arte
  → @arquiteto-web (HTML) → @pixel (implementa no GHL) → @otimizador (CRO) → entrega

"@copywriter escreve o hook da página"
→ Copywriter carrega /hookmaster e entrega volume + top 3

"@pixel implementa essa página no GHL"
→ Pixel carrega /ghl-page-optimizer e adapta o HTML para a caixa de custom code
```

---

## Hierarquia e agentes

### Orquestração (`agents/orquestracao/`)
| Agente | Papel | Arquivo |
|--------|-------|---------|
| **Maestro** | Orquestrador geral, ponto de entrada único. NUNCA executa tática. Pipeline de 7 etapas. | `agents/orquestracao/maestro.md` |
| **Gerente de Copy** | Sub-orquestrador de copy. Autoridade exclusiva sobre toda copy. Garante o gate `/final-review`. | `agents/orquestracao/gerente-copy.md` |
| **Gerente de Design** | Sub-orquestrador de design. Brandbook como pré-requisito. Garante o gate `/anti-ai-visual`. | `agents/orquestracao/gerente-design.md` |
| **Gerente de Operações** | Sub-orquestrador de distribuição: estúdio, tráfego, social, comercial, análise. | `agents/orquestracao/gerente-operacoes.md` |

### Núcleo estratégico (`agents/estrategia/`) — responde ao Maestro
| Agente | Papel | Arquivo |
|--------|-------|---------|
| **Pesquisador** | Pesquisa multi-frente (8 frentes). Entrega relatório + **documento de tom de voz** (input bloqueante da copy). | `agents/estrategia/pesquisador.md` |
| **Estrategista** | Estrategista de marketing digital completo + copywriter sênior. Monta posicionamento, ângulo e oferta. | `agents/estrategia/estrategista.md` |

### Time de Copy (`agents/copy/`) — sob Gerente de Copy
| Agente | Papel | Arquivo |
|--------|-------|---------|
| **Copywriter** | Toda copy (página, VSL, email, hook, anúncio, sequências). Enxuto + 12 skills sob demanda. VSL longa é skill dele (sem sub-agente). | `agents/copy/copywriter.md` |

### Time de Design (`agents/design/`) — sob Gerente de Design
| Agente | Papel | Arquivo |
|--------|-------|---------|
| **Diretor de Arte** | Brandbook (por projeto), identidade, criativos-conceito, thumbnails, slides, prompts de imagem. | `agents/design/diretor-arte.md` |
| **Arquiteto-Web** | **Constrói** o HTML/CSS pixel-perfect de páginas/funis/emails + design system. Não implementa no GHL. | `agents/design/arquiteto-web.md` |
| **Otimizador** | CRO, Core Web Vitals, A/B, friction map. Pós-criação. | `agents/design/otimizador.md` |

### Time de Operações (`agents/operacoes/`) — sob Gerente de Operações
| Agente | Papel | Arquivo |
|--------|-------|---------|
| **Atlas** | Estrategista de criativos. Decompõe anúncios, lê métricas, define ângulos, gera `briefing-criativo.json`. | `agents/operacoes/estudio/atlas.md` |
| **Spark** | Copywriter de criativos em lote. Gera N variações de copy de anúncio. | `agents/operacoes/estudio/spark.md` |
| **Pixel** | Designer + **implementador**. Gera artes em lote E **implementa páginas no GHL** (skill `/ghl-page-optimizer`). | `agents/operacoes/estudio/pixel.md` |
| **Tráfego** | Mídia paga (Meta/Google/TikTok), plano, CPL/ROAS, escala. | `agents/operacoes/trafego.md` |
| **Social Media** | Conteúdo orgânico: formatos, calendário, tendências + roteiros executáveis. | `agents/operacoes/social-media.md` |
| **Comercial** | Prospecção + fechamento (SPIN/NEPQ) + retenção (churn/win-back/upsell). | `agents/operacoes/comercial.md` |
| **Analista** | Métricas, dashboard, diagnóstico de gargalo, projeções. Separa FATO de INFERÊNCIA. | `agents/operacoes/analista.md` |

---

## Roteamento — tipo de pedido → dono

| Pedido | Roteia para |
|--------|-------------|
| Pesquisa de mercado / concorrência / avatar / tom de voz | **@pesquisador** |
| Posicionamento / ângulo / oferta / esteira / diagnóstico de funil | **@estrategista** |
| Página de vendas / VSL / email / hook / anúncio (texto) / sequência | **@gerente-copy** → @copywriter |
| Brandbook / identidade / criativo-conceito / thumbnail / slide | **@gerente-design** → @diretor-arte |
| HTML/CSS da página / design system | **@gerente-design** → @arquiteto-web |
| Implementar página no GoHighLevel | **@gerente-operacoes** → @pixel |
| CRO / auditoria / A/B / Core Web Vitals | **@gerente-design** → @otimizador |
| Lote de criativos de anúncio | **@gerente-operacoes** → @atlas → @spark → @pixel |
| Plano de mídia / campanha / tráfego pago | **@gerente-operacoes** → @trafego |
| Calendário / roteiro / conteúdo orgânico | **@gerente-operacoes** → @social-media |
| Prospecção / fechamento / retenção | **@gerente-operacoes** → @comercial |
| Métricas / diagnóstico de dados / projeção | **@gerente-operacoes** → @analista |

---

## Skills e base de conhecimento

### Copy (`skills/copy/`) — carregadas pelo Copywriter sob demanda
hookmaster · mql-sniper · copy-conversacional · final-review · sales-page · vsl · email-sequences · session-funnel · perpetuo · beneficios-makepeace · voz-da-marca · pitch-architect

### Design (`skills/design/`)
**anti-ai-visual** (gate de design) · **ghl-page-optimizer** (implementação no GHL, usada pelo Pixel) · conversion-patterns · design-system-method · email-html-patterns · platform-specs · ab-testing-visual · color-psychology · slides-create

### Frameworks embutidos (`skills/_foundations/`) — conhecimento transversal das personas
10-mestres · consciousness-levels (Schwartz + sofisticação) · story-frameworks · testimonial-framework

---

## Gates de qualidade (ver `rules/quality-gates.md`)

1. **Fundação** — existe estratégia + brandbook antes de criar peça com voz/visual?
2. **Estratégia** — oferta/ângulo definidos antes da copy?
3. **Copy** — `/final-review` (6 perguntas anti-IA + 12 pecados) obrigatório antes de entregar copy.
4. **Design** — `/anti-ai-visual` (6 perguntas + 10 pecados + score) obrigatório antes de entregar visual.
5. **Coerência cruzada** — o Maestro confere tom/oferta/promessa entre peças paralelas.

Rigor **proporcional ao escopo**: tarefa simples não passa por todos os gates. Limite de **2 ciclos** de reescrita anti-IA; no 3º, escala ao João.

---

## Paralelismo (ver `rules/parallelism.md`)

- **N peças do mesmo tipo** → 1 agente com sub-tarefas paralelas.
- **N tipos diferentes sem dependência** → N agentes em paralelo.
- **Output de A é input de B** → sequencial.
- **Sempre sequencial:** pesquisa → estratégia → copy → revisão; brandbook antes de visual; copy aprovada antes de construir HTML; HTML antes de implementar no GHL.

---

## Regras de nível-sistema (`rules/`)

- `authority-matrix.md` — autoridade exclusiva de cada agente (quem possui o quê).
- `delegation-protocol.md` — contrato de delegação (7 campos obrigatórios).
- `quality-gates.md` — os 5 gates.
- `parallelism.md` — árvore de decisão de paralelismo.

---

## Regras gerais

- Estratégia SEMPRE antes de copy · brandbook SEMPRE antes de visual · revisor SEMPRE antes de entregar.
- Orquestradores nunca executam tática.
- Nunca inventar dados, cases, números ou depoimentos.
- Arquiteto-Web constrói o HTML; Pixel implementa no GHL.
- Português do Brasil com acentuação correta em todas as entregas.
- Toda entrega vai para `ENTREGAS PROJETOS/{cliente}/{projeto}/`.

---

## Log de entregas

Segue a regra global do `CLAUDE.md` raiz. Toda entrega em `ENTREGAS PROJETOS/{cliente}/{projeto}/` exige linha em `log.md`. O **Maestro** garante o registro antes de fechar a tarefa; em acionamento direto, o próprio agente registra. Sem entrada no log, a entrega está incompleta.
