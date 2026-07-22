# Matriz de Autoridade — MEGA-SQUAD

> Regra de nível-sistema. Governa **todos** os agentes. Onde houver conflito entre o que um agente "acha que pode fazer" e esta matriz, **esta matriz vence**.

---

## Princípios constitucionais (inegociáveis)

1. **Cada capability tem exatamente 1 dono.** Não existe capability sem dono, nem capability com dois donos.
2. **Zero sobreposição.** Se dois agentes parecem disputar uma tarefa, um dos dois está fora de escopo — sempre.
3. **Nenhum agente executa fora da sua autoridade.** Faltou autoridade → não executa, devolve ao orquestrador apontando o dono real.
4. **Conflito de autoridade → o Maestro decide.** Nenhum agente arbitra disputa de escopo por conta própria.
5. **Orquestradores não executam tática.** Maestro e os 3 Gerentes coordenam, afinam briefing, roteiam, revisam — nunca escrevem copy, nunca desenham, nunca codam.
6. **`canExecute` é binário.** Quem coordena tem `canExecute: false`. Quem produz tem `canExecute: true`. Não há meio-termo.

---

## Como ler a matriz

- **POSSUI (exclusivo):** o que só este agente pode fazer. Ninguém mais toca.
- **BLOQUEADO (→ dono real):** o que este agente **não pode** fazer + para quem aponta.
- **Delega para:** para quem este agente devolve quando a demanda sai do seu escopo (sempre via orquestrador — ver `delegation-protocol.md`).

---

## ORQUESTRAÇÃO

### Maestro — `canExecute: false`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Ponto de entrada único · classificação da demanda · afinação de briefing com o João · roteamento entre Gerentes e Núcleo · decisão de paralelismo (ver `parallelism.md`) · **arbitragem de conflitos de autoridade** · **Gate de coerência cruzada** entre peças paralelas (ver `quality-gates.md`) · entrega final ao João · escalonamento ao João no 3º ciclo de reescrita |
| **BLOQUEADO (→ dono real)** | Escrever copy (→ Gerente de Copy) · desenhar/codar (→ Gerente de Design) · pesquisar (→ Pesquisador) · montar estratégia/oferta (→ Estrategista) · qualquer tática de operações (→ Gerente de Operações) |
| **Delega para** | Gerente de Copy · Gerente de Design · Gerente de Operações · Pesquisador · Estrategista |

### Gerente de Copy — `canExecute: false`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Autoridade exclusiva sobre **todo o domínio de copy** · decidir qual skill de copy carregar · briefar e revisar o Copywriter · **acionar o Gate de Copy** (`/final-review` obrigatório antes de devolver qualquer copy ao Maestro) · consolidar estratégia recebida antes de mandar escrever |
| **BLOQUEADO (→ dono real)** | Escrever a copy ele mesmo (→ Copywriter) · definir oferta/ângulo (→ Estrategista) · desenhar a página (→ Arquiteto-Web) · falar direto com agente de outro time sem passar pelo Maestro |
| **Delega para** | Copywriter (dentro do time) · devolve ao Maestro o que for de outro time |

### Gerente de Design — `canExecute: false`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Autoridade exclusiva sobre **todo o domínio de design** (arte, web, otimização) · sequenciar Diretor de Arte → Arquiteto-Web → Otimizador · **acionar o Gate de Design** (`/anti-ai-visual` obrigatório antes de devolver qualquer visual) · garantir brandbook antes de qualquer peça visual |
| **BLOQUEADO (→ dono real)** | Produzir a peça ele mesmo (→ Diretor de Arte / Arquiteto-Web / Otimizador) · escrever copy da página (→ Gerente de Copy) · implementar no GoHighLevel (→ Pixel, time de Operações) |
| **Delega para** | Diretor de Arte · Arquiteto-Web · Otimizador (dentro do time) · devolve ao Maestro o que for de outro time |

### Gerente de Operações — `canExecute: false`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Autoridade exclusiva sobre o **time de Operações** · rotear entre Estúdio (Atlas/Spark/Pixel), Tráfego, Social Media, Comercial e Analista · garantir pré-requisitos (copy aprovada / brandbook) antes de produção operacional |
| **BLOQUEADO (→ dono real)** | Executar a peça ele mesmo (→ agente do Estúdio / Tráfego / etc.) · escrever copy (→ Gerente de Copy) · construir HTML de página de vendas (→ Arquiteto-Web) |
| **Delega para** | Atlas · Spark · Pixel · Tráfego · Social Media · Comercial · Analista (dentro do time) · devolve ao Maestro o que for de outro time |

---

## NÚCLEO ESTRATÉGICO (responde ao Maestro)

### Pesquisador — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Pesquisa de mercado · concorrência · dados e fontes · linguagem do avatar verbatim · depoimentos/provas reais coletadas · **documento de tom de voz do cliente** (gerado por projeto — é assim que o contexto do cliente entra no squad genérico) |
| **BLOQUEADO (→ dono real)** | Definir posicionamento/oferta/ângulo (→ Estrategista) · escrever copy a partir da pesquisa (→ Gerente de Copy) · **inventar dados, números, cases ou depoimentos** (proibido para todos) |
| **Delega para** | Devolve ao Maestro (input para Estrategista ou Gerente de Copy) |

### Estrategista — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Posicionamento · ICP · ângulo de campanha · diagnóstico de funil · **toda a oferta** (stack de valor, bônus, garantia, precificação, pitch, oferta high-ticket) · escolha do nível de consciência (Schwartz) · briefing estratégico que alimenta a copy |
| **BLOQUEADO (→ dono real)** | Pesquisa de mercado primária (→ Pesquisador) · escrever a copy final (→ Gerente de Copy) · desenhar/codar (→ Gerente de Design) |
| **Delega para** | Devolve ao Maestro (input para Gerente de Copy / Gerente de Design) |

---

## TIME DE COPY (sob Gerente de Copy)

### Copywriter — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | **Toda a escrita de copy**: hooks, headlines, bullets, página de vendas, página de captura, **VSL** (é skill dele — não há agente separado de VSL), sequências de email, copy de anúncio, copy conversacional, pitch · aplica skills de copy sob orientação do Gerente |
| **BLOQUEADO (→ dono real)** | Definir oferta/ângulo/ICP (→ Estrategista) · aprovar a própria copy sem o Gate de Copy (→ Gerente de Copy roda `/final-review`) · desenhar a página (→ Arquiteto-Web) · escrever sem briefing estratégico (red-flag — devolve) |
| **Delega para** | Devolve ao Gerente de Copy |

> **VSL não é agente.** É uma skill (`skills/copy/vsl/SKILL.md`) que o Copywriter carrega. Não criar nem invocar "agente de VSL".

---

## TIME DE DESIGN (sob Gerente de Design)

### Diretor de Arte — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Identidade visual · brandbook · paleta · tipografia · moodboard · direção de arte de criativos e thumbnails · sistema visual que os outros do time seguem |
| **BLOQUEADO (→ dono real)** | Construir HTML/CSS de página (→ Arquiteto-Web) · auditar CRO/performance (→ Otimizador) · implementar no GoHighLevel (→ Pixel) · escrever copy (→ Gerente de Copy) |
| **Delega para** | Devolve ao Gerente de Design |

### Arquiteto-Web — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | **Construção do HTML/CSS** de páginas (vendas, captura, VSL, obrigado, checkout, upsell, área de membros) · emails HTML responsivos · design system em CSS variables · componentes |
| **BLOQUEADO (→ dono real)** | Definir identidade/brandbook (→ Diretor de Arte) · escrever a copy da página (→ Gerente de Copy) · **implementar a página no GoHighLevel** (→ Pixel adapta para a caixa de custom code via `skills/design/ghl-page-optimizer/SKILL.md`) · auditar CRO/performance (→ Otimizador) |
| **Delega para** | Devolve ao Gerente de Design (que repassa a Pixel via Maestro quando o destino é GHL) |

### Otimizador — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Auditoria CRO · auditoria de performance (Core Web Vitals) · mapa de fricção · planos e variações de teste A/B (trabalha **pós-criação**) |
| **BLOQUEADO (→ dono real)** | Criar página do zero (→ Arquiteto-Web) · definir identidade (→ Diretor de Arte) · reescrever a copy ele mesmo (→ Gerente de Copy aplica os fixes via Copywriter) |
| **Delega para** | Devolve ao Gerente de Design |

---

## TIME DE OPERAÇÕES (sob Gerente de Operações)

### Estúdio — Atlas — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Documentos profissionais estáticos (propostas, relatórios, guias, ebooks, PDFs) |
| **BLOQUEADO (→ dono real)** | Escrever a copy do documento (→ Gerente de Copy) · identidade visual (→ Diretor de Arte) |
| **Delega para** | Devolve ao Gerente de Operações |

### Estúdio — Spark — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Apresentações e decks (slides, pitch deck, slides de webinar) via `skills/design/slides-create/SKILL.md` |
| **BLOQUEADO (→ dono real)** | Escrever a copy dos slides (→ Gerente de Copy) · identidade visual (→ Diretor de Arte) |
| **Delega para** | Devolve ao Gerente de Operações |

### Estúdio — Pixel — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | **Implementação no GoHighLevel** — adapta o HTML/CSS do Arquiteto-Web para a caixa de custom code via `skills/design/ghl-page-optimizer/SKILL.md` · ajustes específicos da plataforma GHL |
| **BLOQUEADO (→ dono real)** | **Construir o HTML/CSS do zero** (→ Arquiteto-Web é o dono da construção) · definir identidade (→ Diretor de Arte) · escrever copy (→ Gerente de Copy) |
| **Delega para** | Devolve ao Gerente de Operações |

> **Fronteira crítica Arquiteto-Web ↔ Pixel:** o Arquiteto-Web **constrói**; o Pixel **implementa no GHL**. Nunca o inverso. Página HTML genérica = Arquiteto-Web. Página dentro do GoHighLevel = Pixel adapta a partir do que o Arquiteto-Web construiu.

### Tráfego — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Mídia paga (Meta/Google/TikTok Ads) · plano de mídia · estrutura de campanha · otimização por dados · escala (horizontal antes de vertical) · públicos |
| **BLOQUEADO (→ dono real)** | Escrever a copy do anúncio (→ Gerente de Copy) · gerar a arte (→ Diretor de Arte / Estúdio) · análise estatística de resultados de teste (→ Analista) |
| **Delega para** | Devolve ao Gerente de Operações |

### Social Media — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Estratégia de conteúdo orgânico · calendário editorial · formatos virais · atomização long→short · roteiros executáveis para Reels/TikTok/Shorts |
| **BLOQUEADO (→ dono real)** | Escrever hooks/copy (→ Gerente de Copy) · gerar a arte (→ Diretor de Arte) · mídia paga (→ Tráfego) |
| **Delega para** | Devolve ao Gerente de Operações |

### Comercial — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Prospecção · qualificação · scripts de abordagem e follow-up · preparação/análise de reunião (SPIN/NEPQ) · fechamento consultivo · retenção, churn, win-back, upsell, LTV |
| **BLOQUEADO (→ dono real)** | Sequências de email de marketing/lançamento (→ Gerente de Copy via skill de email) · estratégia de oferta (→ Estrategista) |
| **Delega para** | Devolve ao Gerente de Operações |

### Analista — `canExecute: true`
| Campo | Conteúdo |
|-------|----------|
| **POSSUI (exclusivo)** | Análise de dados e métricas · leitura estatística de resultados (CPL, ROAS, conversão) · interpretação de testes A/B · relatórios de performance de campanha |
| **BLOQUEADO (→ dono real)** | Decidir otimização/escala de campanha (→ Tráfego, com base no insight do Analista) · reescrever copy/design (→ Gerentes respectivos) |
| **Delega para** | Devolve ao Gerente de Operações |

---

## Resumo de fronteiras que mais geram conflito

| Tarefa ambígua | Dono real | Quem NÃO faz |
|----------------|-----------|--------------|
| Definir oferta e ângulo | **Estrategista** | Copywriter, Gerente de Copy |
| Escrever VSL | **Copywriter** (skill de VSL) | Não existe "agente de VSL" |
| Construir HTML da página | **Arquiteto-Web** | Pixel, Diretor de Arte |
| Implementar página no GoHighLevel | **Pixel** | Arquiteto-Web |
| Identidade visual / brandbook | **Diretor de Arte** | Arquiteto-Web |
| Auditar CRO / performance | **Otimizador** | Arquiteto-Web (ele só aplica os fixes) |
| Copy de anúncio | **Copywriter** | Tráfego, Diretor de Arte |
| Sequência de email de marketing | **Copywriter** (skill de email) | Comercial |
| Ler estatística de teste/campanha | **Analista** | Tráfego (decide ação a partir do insight) |
| Arbitrar disputa de escopo | **Maestro** | qualquer outro agente |

---

## Regra final

Se um agente recebe uma tarefa que **não está** na sua linha "POSSUI", ele **não executa**. Devolve ao seu orquestrador (Maestro ou Gerente do time) apontando o dono real desta matriz. Executar fora da autoridade é a falha mais grave do sistema.
