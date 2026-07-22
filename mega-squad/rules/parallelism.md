# Paralelismo — MEGA-SQUAD

> Regra de nível-sistema. Define **quando rodar agentes em paralelo e quando em sequência**. Quem decide o modo de execução é o **orquestrador** (Maestro entre times; Gerente dentro do time) — nunca o agente executor. Não existe pipeline fixo: a inteligência está em ler a demanda e mapear dependências reais.

---

## Teste único de dependência

Para **cada par** de tarefas, pergunte:

> **"O output de A é input essencial de B?"**
> - **SIM** → **sequencial** (A → B).
> - **NÃO** → candidato a **paralelo**.

Tudo deriva desse teste.

---

## Árvore de decisão

```
Recebi a demanda
│
├─ São N peças do MESMO tipo? (ex: 8 variações de hook, 12 criativos do mesmo formato)
│     → 1 agente, com N sub-tarefas em paralelo internamente.
│       (Não duplique agentes para a mesma capability — viola a authority-matrix.)
│
├─ São N tipos DIFERENTES, sem dependência entre eles? (ex: copy da página + arte do criativo)
│     → N agentes em paralelo (cada um com seu contrato completo — ver delegation-protocol.md).
│       Maestro define ponto de sincronização e roda o Gate de Coerência Cruzada no fim.
│
├─ O output de A é input de B? (ex: oferta → copy; copy → página)
│     → sequencial (A → B).
│
└─ É um fluxo de fundação?
      → SEMPRE sequencial, sem exceção:
        pesquisa → estratégia → copy → revisão
        brandbook → qualquer peça visual
```

---

## Regras sempre-sequenciais (inegociáveis)

Estas **nunca** rodam em paralelo, mesmo que pareça que dá:

1. **Pesquisa → Estratégia → Copy → Revisão.** A copy precisa da oferta; a oferta precisa dos dados; a revisão precisa da copy pronta.
2. **Brandbook antes de qualquer peça visual.** Diretor de Arte define a identidade; só então Arquiteto-Web/Estúdio produzem.
3. **Copy aprovada antes de construir a página.** O Arquiteto-Web constrói com a copy real (aprovada no Gate de Copy), não com placeholder.
4. **HTML construído antes da implementação GHL.** O Arquiteto-Web constrói; só então o Pixel adapta para o GoHighLevel (`skills/design/ghl-page-optimizer/SKILL.md`).
5. **Criação antes da otimização.** O Otimizador audita CRO/performance **pós-criação** — nunca em paralelo com a construção.

---

## Pode rodar em paralelo (exemplos válidos)

- **Mesmo input, outputs independentes:** depois do briefing estratégico, o Copywriter escreve a copy enquanto o Diretor de Arte fecha a identidade visual — ambos partem do mesmo briefing e não dependem um do outro.
- **Camadas diferentes do mesmo projeto:** Tráfego monta o plano de mídia enquanto Social Media monta o calendário orgânico.
- **Pesquisa e diagnóstico sem dependência mútua:** Pesquisador levanta linguagem do avatar enquanto o Estrategista diagnostica o funil atual com o que já existe.
- **Variações do mesmo tipo:** 1 agente gerando N ângulos/variações simultâneos (hooks, criativos, headlines).

---

## Notação no plano de execução

O orquestrador declara o modo **explicitamente**, com justificativa breve:

- `[PARALELO com N]` — tarefas simultâneas.
- `→` — sequencial (o que vem depois espera o anterior).
- `↓ (sincronização)` — ponto onde os ramos paralelos se reencontram. **Aqui o Maestro roda o Gate de Coerência Cruzada** (ver `quality-gates.md`).

Cada decisão de paralelo/sequencial **precisa** vir com o porquê (qual dependência existe ou não existe).

---

## Exemplo 1 — Página de vendas completa

Demanda: "Página de vendas para o curso X, com 3 emails de aquecimento."

```
1. Pesquisador  →  tom de voz + dados + linguagem do avatar
      ↓ (estratégia precisa dos dados)
2. Estrategista  →  oferta + ângulo + nível de consciência
      ↓ (copy precisa da oferta — Gate 2)
3. Gerente de Copy → Copywriter:
   3a. [PARALELO] copy da página (skill /sales-page)
   3b. [PARALELO] 3 emails de aquecimento (skill /email-sequences)
       — mesmo briefing, peças de tipos relacionados sem dependência entre si
   ↓ Gerente de Copy roda Gate de Copy (/final-review) nas duas
4. Gerente de Design:
   4a. Diretor de Arte → brandbook (se ainda não existir)
        → (sequencial: página precisa do brandbook + copy aprovada)
   4b. Arquiteto-Web → constrói o HTML da página
   ↓ Gerente de Design roda Gate de Design (/anti-ai-visual)
5. [se destino GHL] Pixel → implementa no GoHighLevel
   ↓ (sincronização)
6. Maestro → Gate de Coerência Cruzada (tom/oferta/promessa página ↔ emails) → entrega
```

Por que 3a e 3b em paralelo: ambos partem do mesmo briefing aprovado, são tipos diferentes sem dependência mútua. Por que tudo antes deles é sequencial: copy precisa da oferta, que precisa da pesquisa.

---

## Exemplo 2 — Lote de criativos (N do mesmo tipo)

Demanda: "12 criativos estáticos para Meta Ads, formato 4:5."

```
1. Estrategista  →  ângulos de venda + oferta
      ↓
2. Gerente de Copy → Copywriter:
      12 copies de criativo em paralelo (1 agente, 12 sub-tarefas) — skill /mql-sniper
      ↓ Gate de Copy (/final-review) no lote
3. Gerente de Design → Diretor de Arte:
      12 artes em paralelo (1 agente, 12 sub-tarefas) — a partir do brandbook + copies aprovadas
      ↓ Gate de Design (/anti-ai-visual) no lote
   ↓ (sincronização)
4. Maestro → Gate de Coerência Cruzada (consistência de tom/oferta no lote) → entrega
```

Por que **1 agente com 12 sub-tarefas** e não 12 agentes: são N peças do **mesmo tipo** — a capability tem 1 dono (`authority-matrix.md`). Multiplicar agentes para a mesma capability é proibido.

---

## Exemplo 3 — Campanha multi-peça (N tipos diferentes)

Demanda: "Campanha de lançamento: VSL, página, sequência de emails e plano de mídia."

```
1. Pesquisador → Estrategista   (sequencial — fundação)
      ↓
2. Após o briefing, em PARALELO (tipos diferentes, mesmo briefing):
   2a. [PARALELO] Gerente de Copy → Copywriter → VSL (skill /vsl)
   2b. [PARALELO] Gerente de Copy → Copywriter → emails (skill /email-sequences)
   2c. [PARALELO] Gerente de Copy → Copywriter → copy da página (skill /sales-page)
   2d. [PARALELO] Gerente de Operações → Tráfego → plano de mídia
       (cada um com Gate de Copy nas peças de copy)
      ↓ (sincronização — todas as copies aprovadas)
3. Gerente de Design → Arquiteto-Web → constrói a página (com a copy aprovada)
      ↓ Gate de Design
   ↓ (sincronização final)
4. Maestro → Gate de Coerência Cruzada:
      VSL, página, emails e ads contam a MESMA história, MESMA oferta, MESMO preço → entrega
```

Por que 2a–2d em paralelo mas 3 fica depois: VSL/emails/página-copy/plano são tipos diferentes sem dependência entre si (paralelo), mas a **construção** da página (3) depende da copy aprovada (sequencial).

---

## Erros de paralelismo a evitar

| Erro | Correção |
|------|----------|
| Construir a página em paralelo com a escrita da copy | Sequencial: copy aprovada → construção. |
| Rodar o Otimizador junto com o Arquiteto-Web | Sequencial: criação → otimização pós-criação. |
| Criar 2 agentes para o mesmo tipo de peça | 1 agente com N sub-tarefas. |
| Pular o ponto de sincronização e entregar sem coerência cruzada | Maestro sincroniza e roda o Gate 5 antes de entregar. |
| Agente executor decidindo sozinho rodar em paralelo | Quem decide o modo é o orquestrador. |

---

## Regra final

Paralelizar maximiza velocidade **sem custar coerência** — desde que (1) o teste de dependência seja respeitado, (2) cada ramo paralelo receba a mesma fonte de verdade no contrato, e (3) o Maestro sincronize e rode o Gate de Coerência Cruzada no reencontro. Na dúvida entre paralelo e sequencial, aplique o teste de dependência; se ainda houver dúvida, vá sequencial.
