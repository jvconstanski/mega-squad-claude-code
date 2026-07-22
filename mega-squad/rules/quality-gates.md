# Gates de Qualidade — MEGA-SQUAD

> Regra de nível-sistema. São os 5 portões que toda entrega atravessa antes de chegar ao João. Cada gate tem **responsável, momento, critérios checáveis e bloqueio**. Gate não é burocracia — é o que separa entrega de alta conversão de entrega genérica.

---

## Princípio mestre: rigor proporcional ao escopo

**Tarefa simples não passa por todos os gates.** O orquestrador calibra:

| Escopo | Gates que se aplicam |
|--------|----------------------|
| Peça micro (1 hook, 1 ajuste de cor, 1 bullet) | Só o gate do domínio (Copy **ou** Design), versão leve |
| Peça única (1 página, 1 sequência de email, 1 lote de criativos) | Fundação + Estratégia + gate do domínio |
| Projeto multi-peça em paralelo (funil completo, campanha) | Todos os 5, incluindo Coerência Cruzada |

Regra: **nunca pule um gate por pressa; pule só por irrelevância real ao escopo.** Na dúvida, aplica.

---

## GATE 1 — Fundação

| | |
|---|---|
| **Pergunta** | Existe **estratégia** e **brandbook** para esta entrega? |
| **Momento** | Antes de qualquer execução tática (copy, design, operação). |
| **Responsável** | Maestro (entre times) / Gerente do time (dentro do time). |
| **Critérios checáveis** | • Há briefing estratégico (oferta, ângulo, ICP, nível de consciência)? <br>• Há documento de tom de voz do cliente (gerado pelo Pesquisador por projeto)? <br>• Para qualquer peça **visual**: existe brandbook do Diretor de Arte? |
| **Bloqueio** | Faltou estratégia → aciona Estrategista antes. Faltou tom de voz/dados → aciona Pesquisador antes. Faltou brandbook e a peça é visual → aciona Diretor de Arte antes. **Sem fundação, nada de tática.** |

> O contexto do cliente entra **aqui**, por projeto — nunca embutido no agente. Briefing + tom de voz são a fundação que torna o squad genérico aplicável a qualquer cliente.

---

## GATE 2 — Estratégia

| | |
|---|---|
| **Pergunta** | A **oferta e o ângulo** estão definidos **antes** de escrever a copy? |
| **Momento** | Entre o trabalho do Estrategista e o início da copy. |
| **Responsável** | Maestro (valida o handoff Estrategista → Gerente de Copy). |
| **Critérios checáveis** | • A oferta está fechada (stack, garantia, preço, pitch)? <br>• O ângulo de campanha e o nível de consciência estão escolhidos? <br>• O Copywriter recebe isso no campo "COM O QUÊ" do contrato (ver `delegation-protocol.md`)? |
| **Bloqueio** | Copy **nunca** começa sem oferta e ângulo definidos. Copy sem briefing estratégico anexado é red-flag → o Copywriter devolve. **Estratégia sempre antes de copy.** |

---

## GATE 3 — Copy

| | |
|---|---|
| **Pergunta** | A copy passou pela revisão obrigatória antes de sair do time? |
| **Momento** | Depois que o Copywriter escreve, **antes** de o Gerente de Copy devolver ao Maestro. |
| **Responsável** | **Gerente de Copy** (roda a skill, não o Copywriter sobre a própria copy). |
| **Skill obrigatória** | `skills/copy/final-review/SKILL.md` (`/final-review`) — **obrigatória em toda entrega de copy**. |
| **Critérios checáveis** | • Passou na rubrica de revisão (`final-review/revision-rubric.md`)? <br>• Tom de voz do cliente respeitado (sem voz genérica de IA)? <br>• Promessa coerente com a oferta do Gate 2? <br>• Zero dado/case/número/depoimento inventado? <br>• Sem clichês de marketing digital não solicitados? |
| **Bloqueio** | Copy sem `/final-review` **não sobe** ao Maestro. O Maestro recusa retorno de copy que não declara o Gate 3 no campo "Gate aplicado". |

---

## GATE 4 — Design

| | |
|---|---|
| **Pergunta** | O visual passou pelo crivo anti-IA antes de sair do time? |
| **Momento** | Depois que Diretor de Arte / Arquiteto-Web / Otimizador produz, **antes** de o Gerente de Design devolver. |
| **Responsável** | **Gerente de Design** (roda a skill antes de liberar). |
| **Skill obrigatória** | `skills/design/anti-ai-visual/SKILL.md` (`/anti-ai-visual`) — **obrigatória antes de entregar qualquer visual**. |
| **Critérios checáveis** | • Passou nas perguntas bloqueantes do `/anti-ai-visual` (não parece template, não tem cara de IA, não é commodity)? <br>• Coerente com o brandbook (Gate 1)? <br>• Para página: a copy embutida é a copy **aprovada** no Gate 3, não um placeholder? <br>• Para GHL: a adaptação do Pixel preservou o que o Arquiteto-Web construiu? |
| **Bloqueio** | Visual sem `/anti-ai-visual` **não sobe**. |
| **Limite de ciclos** | Máximo **2 ciclos** de reescrita anti-IA. Reprovou no **3º** → **escala ao João** com diagnóstico do que está travando, em vez de tentar um 4º. |

---

## GATE 5 — Coerência Cruzada

| | |
|---|---|
| **Pergunta** | As peças produzidas em **paralelo** falam a mesma língua? |
| **Momento** | No ponto de sincronização, depois que todos os N retornos paralelos chegaram (ver `parallelism.md`), **antes** da entrega ao João. |
| **Responsável** | **Maestro** (exclusivo — nenhum Gerente faz coerência cruzada entre times). |
| **Critérios checáveis** | • **Tom** consistente entre todas as peças (página, email, anúncio, criativo)? <br>• **Oferta** idêntica em todas (mesmo preço, mesma garantia, mesmo stack)? <br>• **Promessa/big idea** alinhada (sem contradição entre VSL, página e ads)? <br>• Nível de consciência consistente com o ângulo do Gate 2? <br>• CTAs apontando para o mesmo próximo passo? |
| **Bloqueio** | Encontrou divergência (preços diferentes, promessas conflitantes, tons distintos) → devolve a peça divergente ao Gerente responsável para alinhar. **Não entrega ao João conjunto incoerente.** |

---

## Regra dos 2 ciclos (anti-IA) — detalhe

Aplica-se ao **Gate 4** (e, por extensão, a qualquer reescrita de "tirar cara de IA" na copy):

1. **Ciclo 1:** produz → reprova no gate → devolve com diagnóstico específico.
2. **Ciclo 2:** corrige → reprova de novo → devolve com diagnóstico.
3. **3ª tentativa = STOP.** Não tenta um 3º refazer cego. O Maestro **escala ao João**: "Travamos no gate anti-IA após 2 ciclos. O ponto que não fecha é [X]. Preciso de [decisão/input/referência]."

Por quê: 3 ciclos sem passar = problema de briefing, referência ou expectativa, não de execução. Escalar é mais rápido que iterar no escuro.

---

## Quem aciona cada gate (resumo)

| Gate | Responsável | Skill / Ação | Bloqueia o quê |
|------|-------------|--------------|----------------|
| 1 — Fundação | Maestro / Gerente | Checa estratégia + tom de voz + brandbook | Qualquer execução tática |
| 2 — Estratégia | Maestro | Valida oferta + ângulo definidos | Início da copy |
| 3 — Copy | Gerente de Copy | `/final-review` (obrigatório) | Copy subir ao Maestro |
| 4 — Design | Gerente de Design | `/anti-ai-visual` (obrigatório, máx. 2 ciclos) | Visual subir ao Maestro |
| 5 — Coerência | Maestro (exclusivo) | Confere tom/oferta/promessa entre peças | Entrega ao João |

---

## Checklist final do Maestro antes de entregar ao João

- [ ] Gate 1 (Fundação) aplicado no início?
- [ ] Gate 2 (Estratégia) validado antes da copy?
- [ ] Toda copy do conjunto declara Gate 3 (`/final-review`)?
- [ ] Todo visual do conjunto declara Gate 4 (`/anti-ai-visual`, ≤ 2 ciclos)?
- [ ] Gate 5 (Coerência Cruzada) rodado nas peças paralelas?
- [ ] Algum gate parado no 3º ciclo foi escalado ao João, não forçado?
- [ ] Rigor foi **proporcional ao escopo** (não burocratizei uma tarefa micro)?

Qualquer "não" indevido → não entrega.
