---
name: anti-ai-visual
description: Use ANTES de entregar qualquer peça visual (criativo, página, email, thumbnail, slide, carrossel) para rejeitar automaticamente padrões com "cara de IA" — 10 pecados capitais do design IA + 6 perguntas bloqueantes. Consumida obrigatoriamente por @diretor-visual e @arquiteto-web.
argument-hint: "[descrição da peça ou anexo visual para checar]"
metadata:
  version: 1.0.0
  consumed_by: "@diretor-visual e @arquiteto-web (Time de Design)"
---

# Anti-IA Visual — Protocolo de rejeição de design com "cara de IA"

Skill obrigatória ANTES de qualquer entrega visual do Time de Design. Distinta de `/final-review` (que cuida de anti-IA em **copy** textual); esta foca em **design/visual** (paleta, tipografia, layout, fotos, ícones).

---

## Purpose

Rejeitar automaticamente qualquer peça visual que tenha aparência, layout, tipografia, paleta ou fotografia gerada por IA / template / commodity. Filtro bloqueante: design que falha em qualquer um dos pecados volta para refação.

## When to Use

- Antes de entregar qualquer brandbook, identidade visual, criativo, página web, email, thumbnail, slide, carrossel
- Quando recebe feedback "isso tem cara de IA" ou "isso parece template"
- Auditoria de design existente (cliente quer saber se peça está commodity)
- Validação visual de entrega do `@diretor-visual` ou `@arquiteto-web` antes de mandar para cliente

## When NOT to Use

- Audit de copy textual (anti-IA de texto) → usar `/final-review`
- Audit de CRO ou performance → usar `@otimizador *audit-cro` ou `*audit-performance`

---

## 6 Perguntas Bloqueantes (rodar ANTES de qualquer entrega)

| # | Pergunta | Se SIM |
|---|----------|--------|
| 1 | Isso parece que foi a IA que fez? | REFAZER |
| 2 | Uma pessoa comum desconfiaria de IA? | REFAZER |
| 3 | Poderia ter saído de um template do ChatGPT/Midjourney/Canva? | REFAZER |
| 4 | Tem algum dos 10 pecados capitais abaixo? | CORRIGIR |
| 5 | O visual é único ou poderia ser de qualquer outro projeto? | Se genérico, REFAZER |
| 6 | Acentuação 100% correta em todo texto do criativo? | Se NÃO, CORRIGIR |

Se QUALQUER resposta reprovar → entrega REJEITADA, volta para o agente produtor.

---

## OS 10 PECADOS CAPITAIS DO DESIGN DE IA (rejeição automática)

### Pecado #1 — Gradientes clichê
Gradientes **roxo→azul, rosa→cyan, neon genérico** são a marca d'água visual #1 de IA.
- **REGRA:** gradientes vindos do brandbook OU paletas intencionais com história.
- **Exemplo ruim:** `linear-gradient(135deg, #667EEA 0%, #764BA2 100%)` (Stripe-style copiado)
- **Exemplo bom:** gradiente da paleta do brandbook + transparência sutil

### Pecado #2 — Fontes genéricas
**Inter, Roboto, Arial, Open Sans, Montserrat, Poppins, Lato** = design commodity.
- **REGRA:** tipografia premium e distintiva. Cada projeto com fontes únicas.
- **Alternativas premium gratuitas (Google Fonts):**
  - Serifa editorial: Cormorant Garamond, Playfair Display, Tiempos, EB Garamond
  - Sans humanista: Söhne (paid), GT Walsheim (paid), Manrope, Outfit, Sora
  - Display: Anton, Bebas Neue, Archivo Black, Unbounded
  - Mono: JetBrains Mono, Fira Code, Space Mono

### Pecado #3 — Layout de template (hero + 3 cards + FAQ)
IA SEMPRE gera a mesma estrutura: hero centralizado, 3 colunas simétricas, seções repetitivas.
- **REGRA:** layouts assimétricos, quebras de grid, composições ousadas e únicas.
- **Sinais:** 3 cards lado a lado iguais · hero com texto centrado · alternância previsível de seções claras/escuras
- **Correção:** quebrar a simetria — composição editorial com elementos sobrepostos, posições não-óbvias

### Pecado #4 — Emojis e ícones genéricos
✅🚀💡🎯🔥⭐ como decoração = assinatura nº1 de "IA fez isso".
Ícones FontAwesome básico, Material genérico = commodity.
- **REGRA:** zero emojis como decoração. Ícones apenas SVG custom OU fotografia real.
- **Permitido:** ícones SVG desenhados especificamente pro projeto (com mesma personalidade da tipografia)

### Pecado #5 — Simetria perfeita e previsível
Todos os cards iguais, todas as seções com mesmo ritmo, espaçamento uniforme.
- **REGRA:** hierarquia visual radical. Variação entre seções. Ritmo irregular.
- **Como aplicar:** alguma seção ocupa viewport inteiro · outra é compacta · uma terça tem layout split · tamanhos de bloco variam intencionalmente

### Pecado #6 — Ilustrações 3D infantis
Blobs coloridos, personagens cartoon, ícones isométricos fofinhos = estilo IA 2023-2025.
- **REGRA:** fotografia real, texturas editoriais, geração IA disruptiva quando instruído.
- **Substituir por:** fotografia de produto real · screenshots reais do app/produto · texturas (grain, paper, fabric) · gradientes do brandbook

### Pecado #7 — Backgrounds chapados sem profundidade
Cor sólida única sem textura, camadas ou variação = amadorismo visual.
- **REGRA:** backgrounds com atmosfera (camadas, texturas sutis, gradientes intencionais, overlays).
- **Técnicas:** noise/grain CSS (`background-image: url("data:image/svg+xml;...")`) · gradientes radiais ao invés de lineares · blend modes

### Pecado #8 — Bordas arredondadas uniformes
Mesmo `border-radius: 16px` em TUDO — botões, cards, imagens, containers.
- **REGRA:** variar raios. Misturar cantos vivos com arredondados. Intenção > uniformidade.
- **Estratégia:** botões pill (radius 999) · cards `radius-md` (8-12px) · imagens com cantos vivos · containers `radius-lg` (16-24px) — mas variando intencionalmente, não todos iguais

### Pecado #9 — Fotos de banco genéricas
Pessoa sorrindo pro computador, handshake corporativo, "token diversity", woman-with-coffee-and-laptop.
- **REGRA:** fotos reais do expert OU imagens com tratamento editorial único.
- **Tratamentos que ajudam:** duotone aplicado à foto · alta granulação (grain) · contraste editorial intenso · recorte editorial (não selfie quadrada centrada)

### Pecado #10 — Paleta monocromática sem contraste
Só tons de azul (clichê SaaS), só tons de roxo, sem acento de cor, sem tensão visual.
- **REGRA:** paletas com contraste intencional, acentos cromáticos, tensão visual.
- **Padrões fortes:**
  - Noir + 1 acento (preto + neon)
  - Paleta editorial (tons terra + 1 vivid)
  - Monochrome + alta granulação (cria textura visual)

---

## REGRAS POR ÁREA

### Design/Criativos — TOLERÂNCIA ZERO

**PROIBIDO:**
- Emojis como elementos visuais
- Ícones genéricos (FontAwesome, Material básico)
- Ilustrações 3D infantis estilo IA (blobs, personagens cartoon)
- Gradientes clichê (roxo→azul, rosa→cyan, neon genérico)
- Layouts simétricos previsíveis
- Fontes genéricas (Inter, Roboto, Arial, Open Sans, Montserrat, Poppins)
- Backgrounds chapados (cor sólida única sem profundidade)
- Fotos genéricas de banco (pessoa sorrindo pro computador, handshake, token diversity)
- Ícones clichê como metáfora visual (foguete, lâmpada, alvo, engrenagem)
- Mockups de celular/laptop genéricos flutuando
- Textura grain/ruído excessivo
- Glassmorphism mal aplicado (vidro em tudo)
- Bordas arredondadas uniformes em TUDO

**OBRIGATÓRIO:**
- Fotografias reais ou gerações IA disruptivas (quando instruído)
- Tipografia premium com intenção e hierarquia
- Paletas de cores com história e propósito (vindas do brandbook)
- Layouts únicos — nunca repetidos entre peças
- Menos de 60% do espaço com texto — resto com imagem, efeitos, backgrounds
- Efeitos visuais sofisticados (texturas, overlays, blends, camadas)
- Conceito visual único para cada projeto

### Web Design — TOLERÂNCIA ZERO

**PROIBIDO:**
- Emojis em qualquer lugar da página
- Ícones/vetores básicos como decoração
- Backgrounds brancos chapados sem profundidade
- Layouts de template (hero centralizado + 3 cards + FAQ)
- Fontes genéricas
- Seções idênticas sem variação visual
- Cards brancos sem sombra em fundo branco
- Bullet points com checkmarks coloridos
- Hero sections com texto centralizado sobre gradiente genérico
- Testimonial cards todos iguais
- CTA buttons todos do mesmo tamanho/cor/formato

**OBRIGATÓRIO:**
- Banners com imagens reais de alta resolução
- Efeitos CSS sofisticados (parallax, glassmorphism intencional, glow, gradientes em camadas)
- Tipografia massiva de impacto
- Hierarquia visual radical (não tudo do mesmo peso)
- Hero sections com imagem fotográfica real
- Micro-interações e hover states elaborados
- Cara de agência profissional de 8 dígitos
- Variação visual entre seções (cada seção tem personalidade própria)

---

## Workflow

1. **Receber a peça visual** (HTML, screenshot, brandbook, criativo)
2. **Rodar as 6 perguntas bloqueantes**
3. **Checar contra os 10 pecados capitais** (1 por 1, sem pular)
4. **Aplicar regras por área** (criativo OU web)
5. **Diagnosticar:** lista de pecados violados + nível de severidade
6. **Decisão:**
   - 0 pecados → APROVADO ✅
   - 1-2 pecados leves → REVIEW (corrigir e re-checar)
   - 3+ pecados OU 1 pecado grave (fonte commodity / layout template / emoji-decoração) → REFAZER ❌

## Output Format

```markdown
## Anti-IA Visual — Auditoria de [Nome da Peça]

### 6 Perguntas Bloqueantes
1. [Q] Parece IA?              → SIM / NÃO
2. [Q] Pessoa comum desconfia? → SIM / NÃO
3. [Q] Poderia ser template?   → SIM / NÃO
4. [Q] Tem pecado capital?     → SIM / NÃO
5. [Q] Visual único?           → SIM / NÃO
6. [Q] Acentuação correta?     → SIM / NÃO

### 10 Pecados Capitais
| # | Pecado | Status | Observação |
|---|--------|--------|------------|
| 1 | Gradientes clichê | ✅/❌ | [se ❌: gradiente roxo-azul em CSS linha X] |
| 2 | Fontes genéricas | ✅/❌ | [se ❌: usando Inter — trocar por Manrope/Sora] |
| 3 | Layout de template | ✅/❌ | [se ❌: hero centralizado + 3 cards — quebrar grid] |
| 4 | Emojis/ícones genéricos | ✅/❌ | [se ❌: 🚀💡⭐ usados como bullets — substituir por SVG ou remover] |
| 5 | Simetria perfeita | ✅/❌ | [se ❌: todas seções com mesmo ritmo — variar] |
| 6 | Ilustrações 3D infantis | ✅/❌ | [se ❌: blob roxo no hero — substituir por foto real ou textura] |
| 7 | Background chapado | ✅/❌ | [se ❌: bg #FFFFFF sem variação — adicionar grain/gradient/textura] |
| 8 | Bordas arredondadas uniformes | ✅/❌ | [se ❌: todos elementos com radius 16px — variar intencionalmente] |
| 9 | Fotos de banco genéricas | ✅/❌ | [se ❌: handshake no hero — substituir por foto real ou tratamento editorial] |
| 10 | Paleta monocromática sem contraste | ✅/❌ | [se ❌: só tons de azul — adicionar acento cromático] |

### Score
Pecados violados: X/10
Decisão: APROVADO ✅ (0 pecados) / REVIEW ⚠️ (1-2 leves) / REFAZER ❌ (3+ ou 1 grave)

### Correções priorizadas
1. [Correção mais impactante]
2. [Próxima]
3. [...]
```

---

## Examples

### Example 1: Landing page com cara de IA

**Input:** HTML de landing page com:
- Fonte: Inter
- Hero centralizado + 3 cards de "features" abaixo
- Gradiente roxo→azul no hero
- Emojis 🚀💡⭐ nos cards
- 3 cards iguais com border-radius 16px
- Foto de stock "mulher rindo pro computador"

**Output:**
```
## Anti-IA Visual — Landing Page Cliente X

### 6 Perguntas Bloqueantes
1. Parece IA? → SIM
2. Pessoa comum desconfia? → SIM
3. Poderia ser template? → SIM (parece copy de Notion / Linear / Stripe)
4. Tem pecado capital? → SIM (vários)
5. Visual único? → NÃO

### 10 Pecados Capitais — 7 violações
1. ❌ Gradiente clichê (roxo→azul Stripe-style)
2. ❌ Inter (commodity SaaS)
3. ❌ Layout hero centrado + 3 cards (template IA)
4. ❌ Emojis decorativos (🚀💡⭐)
5. ❌ Simetria perfeita entre cards
7. ❌ Background chapado branco sem textura
8. ❌ Bordas arredondadas uniformes 16px
9. ❌ Stock photo genérica

### Score
Pecados: 7/10 → REFAZER ❌

### Correções priorizadas
1. **P0:** trocar Inter por par de fontes premium (Cormorant + Manrope)
2. **P0:** quebrar layout hero+3cards — composição editorial com seções de tamanhos variados
3. **P0:** remover gradiente roxo-azul → paleta do brandbook
4. **P0:** trocar emojis por SVG custom OU remover (deixar tipografia falar)
5. **P1:** adicionar grain/textura no background
6. **P1:** variar border-radius (botão pill, cards 12px, imagens cantos vivos)
7. **P1:** trocar stock photo por foto real do expert ou imagem editorial tratada
```

### Example 2: Brandbook aprovado

**Input:** Brandbook de clínica odontológica premium com:
- Paleta: Champagne Mate + Carbon Black + Ouro Cobre + neutros mate
- Tipografia: Cormorant Garamond (headlines) + Söhne (body)
- Identidade fotográfica: still life editorial + macros de instrumentos
- Logo: lettermark com ligadura customizada

**Output:**
```
## Anti-IA Visual — Brandbook Dra. Marina

### 6 Perguntas Bloqueantes
1-6: TODAS NÃO

### 10 Pecados Capitais — 0 violações
Todos ✅

### Score
0/10 → APROVADO ✅

### Observações positivas
- Paleta editorial com tensão (carbon + champagne + ouro) — fora do clichê azul-clínica
- Tipografia premium e distintiva (serifa editorial + sans humanista)
- Identidade fotográfica única (sem stock photo)
- Logo lettermark custom — não genérico
- Conceito visual ("refinamento clínico") consistente
```

---

## Notes

- **Esta skill é OBRIGATÓRIA** antes de qualquer entrega do `@diretor-visual` e `@arquiteto-web`.
- **Distinção com `/final-review`:** anti-ai-visual = design. final-review = copy. Os dois são complementares, não substitutos.
- **Acentuação correta em PT-BR** em todo texto visível das peças (pecado #6 da lista bloqueante).
