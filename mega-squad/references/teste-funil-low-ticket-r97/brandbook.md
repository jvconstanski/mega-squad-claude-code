# Brandbook — Página de Vendas Low-Ticket R$97 · "O ESQUELETO"

> **Agente:** Diretor de Arte (MEGA-SQUAD) · **Para:** @arquiteto-web (aplicação web) · **Gate:** /anti-ai-visual rodado (ver Seção 9)
> **Produto:** O ESQUELETO — o esqueleto completo do seu funil de entrada, pronto para executar · R$97
> **Big Idea (do Estrategista):** META-PROVA — "esta página É o tipo de funil que você vai receber pronto"
> **Mecanismo:** Arquitetura de Funil Reversa (Método Esqueleto-Primeiro)
> **Nota de integridade:** produto genérico, sem cliente real. Todo número/case/depoimento em mockups fica como `[INSERIR DADO REAL]`. Nada inventado.
> **Formato:** tokens prontos para CSS (Seção 3 e 4 traduzem direto em custom properties). Versão V1.

---

## 0. Diagnóstico visual (por que este sistema, e não outro)

**O problema visual deste mercado:** marketing digital de funil é o nicho mais saturado de "cara de IA" que existe — gradiente roxo→azul, Poppins/Inter, hero centralizado, três cards com emoji de foguete, badge "VALOR TOTAL R$4.997 POR R$97" em vermelho piscante. O avatar (Nível 3 de consciência, mercado sofisticação 4-5) **já foi anestesiado por esse visual**. Se a página parecer mais um lançamento, o ceticismo dispara antes da primeira linha de copy.

**A oportunidade:** a Big Idea é meta-prova — "esta página é a demonstração ao vivo do funil que você vai receber". Isso obriga o visual a ser, ele próprio, a prova. Uma página que **parece feita por um arquiteto de funil**, não por um lançador. O visual precisa transmitir: competência estratégica, clareza de engenharia, decisão pronta. Não hype — **rigor**.

**A metáfora visual central (Big Idea visual):**

> **"O RAIO-X DO FUNIL"** — a estética da planta de engenharia / blueprint estrutural sobre superfície escura.
> Você não vê a "carne" (criativos bonitinhos, promessas infladas). Você vê a **ossatura**: a estrutura técnica que sustenta o funil, desenhada com a precisão de quem decide de trás para frente. O esqueleto é literalmente o produto — então o visual mostra estrutura, eixos, medidas, encaixes. É blueprint, não banner.

Isso resolve dois problemas de uma vez: **foge 100% do clichê de marketing digital** (ninguém vende funil com estética de planta de engenharia) e **incorpora o mecanismo** (Arquitetura Reversa = pensar como engenheiro/arquiteto, estrutura antes da estética).

**Personalidade visual (3 adjetivos SIM):** Estrutural · Preciso · Confiante.
**3 adjetivos NÃO:** Hypado · Fofo · Template-genérico.

---

## 1. Conceito de Logo / Marca-Assinatura

> Como é uma página de produto (não uma marca corporativa), a "marca" aqui é uma **assinatura tipográfica + grafismo estrutural**, não um logo institucional completo. Suficiente para selar a página e os checkouts do funil.

### Conceito escolhido: Wordmark estrutural "O ESQUELETO"

- **Tipo:** lettermark/wordmark com grafismo de eixo estrutural.
- **Construção:** "O ESQUELETO" em Fraunces (display, peso black, optical size alto), todo em caixa alta, tracking levemente apertado. A letra **"O"** inicial é tratada como um **nó estrutural** — um círculo fino (stroke, não preenchido) atravessado por uma linha de eixo horizontal (1px, cor âmbar), evocando o ponto de articulação de uma planta / a junta de um esqueleto.
- **Assinatura de apoio (tagline lockup):** abaixo do wordmark, em Söhne-fallback (ver tipografia), caixa alta, tracking largo (`letter-spacing: 0.22em`), tamanho pequeno: `O ESQUELETO COMPLETO DO SEU FUNIL DE ENTRADA`.
- **Variantes:** (1) principal âmbar+osso sobre carvão; (2) monocromática osso sobre carvão; (3) negativa carvão sobre osso (rodapé/checkout claro); (4) ícone isolado = só o "nó O" com eixo, usável como favicon e marca-d'água de seção.

### SVG do ícone-nó (favicon / selo de seção)

```svg
<svg width="64" height="64" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
  <!-- nó estrutural: círculo de osso + eixo âmbar -->
  <circle cx="32" cy="32" r="20" stroke="#E8E2D4" stroke-width="2.5"/>
  <line x1="6" y1="32" x2="58" y2="32" stroke="#C8853F" stroke-width="1.5"/>
  <circle cx="32" cy="32" r="3.5" fill="#C8853F"/>
</svg>
```

**Usos proibidos:** não distorcer proporção; não preencher o "O" com gradiente; não aplicar sobre fundo claro saturado; não usar o wordmark com sombra drop-shadow difusa (mata o caráter de planta técnica).

---

## 2. Núcleo Visual (Big Idea traduzida em estética)

**Conceito central:** *"O raio-X do funil — você vê a estrutura, não o show."*

Tudo na página deriva de três ideias visuais encadeadas:

1. **Superfície escura editorial** (carvão azulado, não preto puro): o ambiente de um drafting table / mesa de projeto à noite. Dá autoridade, foco e contraste — e é o oposto do branco chapado de lançamento.
2. **Linhas de eixo / grid de blueprint**: linhas finas (1px), âmbar ou osso a baixa opacidade, atravessando seções como eixos de uma planta. Marcam medidas, conexões, encaixes. Cada peça do funil (entrada → bump → upsell → downsell) é desenhada como um **bloco estrutural conectado por eixos**.
3. **Âmbar como o "ponto de decisão"**: o acento âmbar-cobre aparece SÓ onde há ação ou decisão estratégica — CTAs, nós de articulação, números-chave. Cor escassa = cor que converte.

**Mood:** mesa de arquiteto à noite · rigor de engenharia · confiança de quem já decidiu. Denso, mas com respiro generoso. Premium sem ser frio — o âmbar traz calor humano à precisão técnica.

---

## 3. Sistema de Cores (tokens prontos para CSS)

> Paleta editorial com **tensão intencional** (escuro profundo + osso quente + âmbar de ação). Foge dos pecados #1 (gradiente clichê) e #10 (monocromático sem contraste). Proporção 60/30/10.

### Tokens

| Papel | Nome | HEX | RGB | CMYK | Pantone aprox. | Uso |
|---|---|---|---|---|---|---|
| **Primária (60%)** | Carvão Drafting | `#13161C` | 19,22,28 | 79,71,60,76 | Black 6 C | Fundo dominante da página, seções escuras, mesa de projeto |
| Primária — camada | Carvão Elevado | `#1B1F27` | 27,31,39 | 75,67,55,67 | 426 C | Cards, blocos estruturais, profundidade sobre o fundo |
| **Secundária (30%)** | Osso / Off-white | `#E8E2D4` | 232,226,212 | 7,8,17,0 | 7527 C | Texto de leitura sobre escuro, linhas de blueprint, seções claras |
| Secundária — sombra | Osso Apagado | `#A7A293` | 167,162,147 | 35,32,42,3 | 7530 C | Texto secundário, captions, labels, eixos discretos |
| **Acento / CTA (10%)** | Âmbar Cobre | `#C8853F` | 200,133,63 | 18,49,82,2 | 159 C | CTA, nós de decisão, números-âncora, eixos ativos. **Cor escassa** |
| Acento — hover | Âmbar Quente | `#D99A52` | 217,154,82 | 12,42,73,1 | 1485 C | Hover de CTA, brilho de borda ativa |
| Apoio frio | Aço Eixo | `#5C6B7A` | 92,107,122 | 56,42,33,5 | 5415 C | Linhas técnicas neutras, eixos secundários, divisores |
| Sucesso / garantia | Verde Sálvia | `#7E9B7A` | 126,155,122 | 51,26,57,6 | 5635 C | Selo de garantia, checks de inclusão (uso pontual, NUNCA como CTA) |

### Regras de uso

- **60% Carvão / 30% Osso / 10% Âmbar.** O âmbar nunca passa de ~10% da área — é o que faz o CTA gritar no squint test.
- **CTA = SEMPRE âmbar** (`#C8853F`) sobre carvão. É a única superfície âmbar grande da página. Em seções claras (osso), CTA continua âmbar com texto carvão.
- **Verde Sálvia** só para garantia/checks. **Proibido** usar verde em CTA (diluiria o âmbar como cor de ação única).
- **Proibido:** azul-tech saturado, roxo, qualquer gradiente roxo→azul/rosa→cyan, vermelho-piscante de escassez. Urgência/alerta, se necessário, em âmbar mais saturado — nunca vermelho de lançamento.

### Gradientes aprovados (derivados da paleta — nunca clichê)

```css
/* Atmosfera de fundo: radial sutil, simula a luz da mesa de projeto. NÃO é gradiente linear de hero. */
--grad-mesa: radial-gradient(120% 80% at 50% 0%, #1B1F27 0%, #13161C 55%, #0E1116 100%);

/* Realce de bloco estrutural ativo (borda/topo de card de oferta) */
--grad-eixo-ativo: linear-gradient(90deg, rgba(200,133,63,0) 0%, #C8853F 50%, rgba(200,133,63,0) 100%);

/* Vinheta de profundidade para seções (não chapado) */
--grad-vinheta: radial-gradient(100% 120% at 50% 0%, rgba(232,226,212,0.04) 0%, rgba(232,226,212,0) 60%);
```

### CSS custom properties (entregar ao Arquiteto-Web)

```css
:root {
  /* — cores — */
  --color-bg:            #13161C;  /* Carvão Drafting (primária 60%) */
  --color-bg-elevated:   #1B1F27;  /* Carvão Elevado (cards/blocos) */
  --color-bg-deep:       #0E1116;  /* base da vinheta radial */
  --color-ink:           #E8E2D4;  /* Osso — texto sobre escuro */
  --color-ink-muted:     #A7A293;  /* Osso Apagado — secundário/caption */
  --color-accent:        #C8853F;  /* Âmbar Cobre — CTA/decisão (10%) */
  --color-accent-hover:  #D99A52;  /* Âmbar Quente — hover */
  --color-axis:          #5C6B7A;  /* Aço Eixo — linhas técnicas */
  --color-success:       #7E9B7A;  /* Verde Sálvia — garantia/checks */

  /* — superfícies derivadas — */
  --surface-card-border: rgba(232,226,212,0.10);
  --surface-axis-line:   rgba(92,107,122,0.35);
  --surface-amber-glow:  rgba(200,133,63,0.18);
}
```

**Acessibilidade (WCAG):** Osso `#E8E2D4` sobre Carvão `#13161C` ≈ 13:1 (AAA). Âmbar `#C8853F` sobre Carvão ≈ 5.6:1 (AA para texto normal, AAA para grande) — CTA com texto carvão sobre âmbar ≈ 5.6:1 (aprovado). Osso Apagado para corpo longo apenas em tamanho ≥16px.

---

## 4. Hierarquia Tipográfica

> Pairing premium: **serifa editorial de alto contraste (display) + grotesque humanista (corpo) + mono técnica (labels de blueprint)**. Foge do pecado #2 (Inter/Poppins/Montserrat). A mono dá o sotaque de "planta técnica" sem custar legibilidade.

### Pares de fonte (todos Google Fonts — gratuitos)

- **Display / Headlines: `Fraunces`** — serifa "old-style" com optical sizing e eixo SOFT/WONK ajustável. Tem personalidade editorial forte, peso black dramático, e um caráter de "documento sério" que sustenta a autoridade. NÃO é a serifa óbvia (Playfair está saturada).
- **Corpo / Leitura: `Geist`** (fallback de `Söhne`) — grotesque humanista contemporânea, neutra-premium, legibilidade altíssima em parágrafo longo de página de vendas. Alternativa aceitável: `Manrope`. **Proibido** Inter/Open Sans/Roboto.
- **Labels / Eixos / Números técnicos: `Geist Mono`** (ou `Space Mono`) — monoespaçada para rótulos de blueprint (`R$97`, `EIXO 01`, `TICKET-ALVO`, contadores), reforçando a metáfora de planta/calculadora. Uso pontual, nunca em parágrafo.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,900&family=Geist:wght@400;500;600;700&family=Geist+Mono:wght@400;500&display=swap" rel="stylesheet">
```
> Se `Geist` não estiver no Google Fonts do ambiente, usar `Manrope` (corpo) e `Space Mono` (técnico) como fallback — ambos premium e não-commodity.

### Escala (tokens)

```css
:root {
  --font-display: "Fraunces", Georgia, serif;
  --font-body:    "Geist", "Manrope", system-ui, sans-serif;
  --font-mono:    "Geist Mono", "Space Mono", ui-monospace, monospace;
}
```

| Nível | Fonte | Peso | Tamanho desktop | Tamanho mobile | Line-height | Uso |
|---|---|---|---|---|---|---|
| H1 (hero) | Fraunces | 900 | 72px | 38px | 1.02 | Headline meta-prova. `opsz` alto, tracking -0.02em |
| H2 (seção) | Fraunces | 900 | 48px | 30px | 1.06 | Abertura de bloco estrutural |
| H3 | Fraunces | 600 | 30px | 23px | 1.15 | Sub-blocos, nome de oferta |
| H4 / kicker | Geist Mono | 500 | 14px | 13px | 1.3 | Label de eixo (`EIXO 03 · O MECANISMO`), caixa alta, `letter-spacing:0.18em`, cor âmbar |
| Body | Geist | 400 | 19px | 17px | 1.65 | Parágrafo de leitura (long-form) — generoso para conversão |
| Body Large | Geist | 500 | 22px | 19px | 1.55 | Frases-âncora, promessa central |
| Body Small | Geist | 400 | 15px | 14px | 1.6 | Notas, sub-textos de bullet |
| Caption | Geist | 400 | 13px | 12px | 1.5 | Legendas, disclaimers (`[INSERIR DADO REAL]`), cor Osso Apagado |
| Quote | Fraunces | 400 italic | 26px | 20px | 1.4 | Frase do avatar / meta-prova destacada |
| Button | Geist | 700 | 18px | 17px | 1 | CTA — `letter-spacing:0.01em` |
| Spec / número | Geist Mono | 500 | varia | varia | 1.2 | `R$97`, `+R$37`, `7 DIAS`, ticket-alvo |

**Justificativa do pairing:** a serifa Fraunces fala alto e com autoridade editorial (o "documento de arquiteto"); a Geist sussurra com clareza no parágrafo longo (legibilidade que página de vendas exige); a mono dá o "carimbo técnico" que prova que isto é engenharia de funil, não copy de lançamento. Três vozes, uma conversa: autoridade → clareza → precisão.

---

## 5. Diretrizes Fotográficas / Imagéticas

> O avatar é cético a fotos de banco (pecado #9). A regra aqui é **quase-zero fotografia de pessoa**. A "imagem" da página é o **diagrama estrutural** — porque o produto é estrutura.

- **Estilo dominante: diagramático, não fotográfico.** O herói visual é o **mapa do funil desenhado como blueprint** (blocos conectados por eixos âmbar: ENTRADA R$97 → BUMP +R$37 → UPSELL R$197 → DOWNSELL R$67). Isso É a meta-prova visual.
- **Se houver foto** (ex: foto real do expert, quando existir): tratamento **duotone carvão+osso**, alto contraste editorial, grain sutil. NUNCA selfie quadrada centrada, NUNCA stock "pessoa rindo pro notebook".
- **Proibido:** ilustração 3D, blobs, mockup de celular flutuando, ícone-foguete/lâmpada/alvo, foto de banco genérica.
- **Tratamentos CSS aprovados:** grain SVG sutil em overlay (≤4% opacidade); blend `multiply`/`soft-light` para integrar qualquer imagem à superfície carvão; duotone via `filter` + overlay âmbar.

```css
/* Grain de mesa de projeto — overlay sutil, evita background chapado (pecado #7) */
.grain::after{
  content:""; position:absolute; inset:0; pointer-events:none; opacity:.04;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='2'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  mix-blend-mode:overlay;
}
```

**Moodboard (referências de tom):** plantas de arquitetura técnica · interface de CAD/blueprint · capa de relatório de engenharia premium · editorial de revista de design denso · drafting table iluminada. **Anti-references:** qualquer página de "lançamento", dashboards SaaS azuis, Canva de infoproduto, gradiente Stripe.

---

## 6. Elementos Gráficos (sistema de blueprint)

O grafismo que amarra a página inteira é o **eixo de blueprint**: linhas finas que conectam, medem e articulam. Tudo é SVG/CSS (escalável, leve, sem emoji).

### a) Eixo estrutural (divisor de seção)
Linha horizontal 1px Aço Eixo, com um **nó âmbar** (círculo 6px) marcando o ponto de conexão entre seções. Substitui o divisor genérico.

```html
<div class="eixo"><span class="no"></span></div>
```
```css
.eixo{position:relative;height:1px;background:var(--surface-axis-line);margin:0 auto;max-width:1080px}
.eixo .no{position:absolute;left:50%;top:50%;width:7px;height:7px;border-radius:50%;
  transform:translate(-50%,-50%);background:var(--color-accent);
  box-shadow:0 0 0 4px rgba(200,133,63,.15)}
```

### b) Label de eixo (kicker)
Marcador de seção em mono: `EIXO 04 · A OFERTA`. Caixa alta, âmbar, tracking largo, precedido de um traço curto (`—`). Numera as seções como etapas de uma planta.

### c) Grid de blueprint (background de seção-chave)
Linhas verticais/horizontais a opacidade baixíssima (≤6%) atrás da seção do mecanismo e do mapa do funil — sugere papel milimetrado/CAD sem competir com o texto.

```css
--bg-blueprint:
  linear-gradient(rgba(92,107,122,.06) 1px, transparent 1px) 0 0/40px 40px,
  linear-gradient(90deg, rgba(92,107,122,.06) 1px, transparent 1px) 0 0/40px 40px;
```

### d) Ícones (SVG custom — NUNCA emoji)
Conjunto desenhado com a mesma DNA do logo: stroke fino (1.5–2px), cantos vivos, geometria de planta. Conceitos: nó/articulação (○+eixo), bloco/módulo (▭ com canto-âmbar), seta de encadeamento (→ de eixo), check de inclusão (✓ em traço técnico). Cor: Osso para neutro, Âmbar só quando é ponto de ação.

### e) Cartão de bloco estrutural (a unidade visual do funil)
Cada peça do funil (entrada, bump, upsell, downsell) é um **bloco** com: canto superior-esquerdo vivo (90°), canto inferior-direito levemente arredondado (assimetria intencional — anti-pecado #8), borda Osso 10%, e uma **fita de eixo âmbar** no topo só no bloco ativo/principal. Número da peça em mono no canto (`01`, `02`...).

### f) Sombras e profundidade (não chapado)
```css
--shadow-bloco:   0 1px 0 rgba(232,226,212,.05) inset, 0 24px 60px -28px rgba(0,0,0,.7);
--shadow-cta:     0 10px 30px -8px rgba(200,133,63,.45);
```

**Regras:** grain e grid são **sutis** (≤6%) — pecado #7 é background chapado, mas excesso de textura também reprova. SVG sempre que possível. Zero glassmorphism difuso.

---

## 7. Tom Visual + Diretrizes de Layout (anti-simetria)

**Mood que a marca provoca:** "isso foi feito por alguém que entende a engenharia disso — não por mais um lançador". Autoridade calma, rigor, decisão pronta. O leitor deve sentir que está lendo um **projeto**, não um anúncio.

### Regras de layout (quebrar o template — pecado #3 e #5)

- **Proibido:** hero centralizado + 3 cards simétricos + FAQ. **Proibido** alternância previsível claro/escuro.
- **Ritmo irregular intencional:** seções variam de altura e densidade. O hero é full-viewport; a seção do mecanismo é larga e respirada; o mapa do funil é um diagrama que ocupa a largura toda; a oferta é um bloco denso e contido; depoimentos (quando houver `[INSERIR DADO REAL]`) ficam em coluna estreita deslocada.
- **Layout split assimétrico:** headline à esquerda alinhada a um eixo vertical âmbar; conteúdo de apoio deslocado à direita. Nunca tudo centrado.
- **Eixo-mestre vertical:** uma linha vertical fina (Aço Eixo, ≤6%) corre por toda a página no terço esquerdo do container, como a margem de uma prancheta — amarra o sistema e marca alinhamento.
- **Respiro:** espaço negativo generoso entre blocos (`clamp(80px, 12vh, 160px)`); long-form precisa de ar para não fatigar.
- **Numeração de eixos:** seções rotuladas `EIXO 01…EIXO 0N` reforçam a sensação de planta sequencial e dão orientação de leitura.

### Botões / CTA (passa no squint test)

```css
.cta{
  font-family:var(--font-body); font-weight:700; font-size:18px; letter-spacing:.01em;
  color:#13161C; background:var(--color-accent);
  padding:20px 40px; border:0; border-radius:6px 14px 6px 14px; /* assimétrico */
  box-shadow:var(--shadow-cta); cursor:pointer;
  transition:transform .15s ease, background .2s ease, box-shadow .2s ease;
  position:relative;
}
.cta:hover{ background:var(--color-accent-hover); transform:translateY(-2px);
  box-shadow:0 16px 40px -8px rgba(200,133,63,.55); }
.cta__spec{ font-family:var(--font-mono); opacity:.8; } /* o "R$97" dentro do botão */
```
- CTA é a **única** superfície âmbar grande → maior contraste da página. Texto carvão sobre âmbar (legível + premium). Toque mínimo 48px (mobile: `width:100%`, `padding:22px`).
- **Border-radius variado por elemento** (anti-pecado #8): CTA `6px 14px 6px 14px` · blocos `4px` cantos vivos com 1 canto arredondado · imagens/diagramas cantos vivos `0`.

### Cards / blocos
Carvão Elevado + borda Osso 10% + sombra de profundidade. Bloco principal de oferta ganha fita de eixo âmbar no topo (`--grad-eixo-ativo`) e leve glow âmbar — é o ponto de decisão.

---

## 8. Guia de Aplicação (mão para o Arquiteto-Web)

### Hierarquia da página long-form (Hook → Headline → Benefício → CTA)

```
EIXO 00 · HERO (full-viewport, carvão + vinheta radial + grid blueprint sutil)
  → Kicker mono âmbar · H1 Fraunces 900 (meta-prova) · sub Body Large ·
    CTA âmbar + spec R$97 · ao lado/abaixo: MINI-DIAGRAMA do funil (a prova visual)
EIXO 01 · O CETICISMO (reconhece "você já viu funil demais") — coluna estreita, muito respiro
EIXO 02 · O DIAGNÓSTICO (problema = arquitetura, não tática) — split assimétrico
EIXO 03 · O MECANISMO — Arquitetura de Funil Reversa — seção larga c/ grid blueprint +
          diagrama dos 5 passos decididos de trás pra frente (blocos + eixos âmbar)
EIXO 04 · A META-PROVA AO VIVO — "repara: você está dentro de um funil agora" —
          o MAPA DO FUNIL desta venda em diagrama (entrada→bump→upsell→downsell)
EIXO 05 · A OFERTA — O ESQUELETO — bloco denso contido, value stack como lista de eixos,
          ancoragem por custo de estrategista [INSERIR DADO REAL], CTA principal
EIXO 06 · GARANTIA — selo Verde Sálvia, 7 dias incondicional, fecha o loop da meta-prova
EIXO 07 · PROVA SOCIAL — [INSERIR DADO REAL]. Sem dado, omitir bloco; a meta-prova carrega
EIXO 08 · FAQ / objeções (5 objeções da estratégia) — acordeão técnico, não cards iguais
EIXO 09 · CTA FINAL + rodapé com wordmark e disclaimer
```

### Regra 60/40
Texto ocupa ≤60% do campo visual de cada seção; ≥40% é respiro + diagrama + grid + eixos. O herói é dominado pelo diagrama do funil, não por bloco de texto.

### CTA recorrente
Repetir o CTA âmbar em pontos de decisão (pós-mecanismo, pós-oferta, pós-garantia, final). Sempre idêntico em cor/forma (consistência), variando só o microcopy de contexto.

### Aplicação no funil (checkout / bump / upsell / downsell)
O sistema se estende às páginas do funil — order bump e upsell herdam carvão+âmbar+osso e os blocos estruturais, reforçando a meta-prova ("o funil que você comprou, funcionando em você"). Bump e checkout podem usar a **variante negativa** (osso de fundo, carvão de texto) para sinalizar transição de etapa sem sair do sistema.

### FAZER × NÃO FAZER
- ✅ Diagrama do funil como herói visual · âmbar só na ação · serifa Fraunces de impacto · eixos numerados · respiro generoso.
- ❌ Gradiente roxo→azul · emoji de foguete · 3 cards iguais · vermelho de escassez · badge "VALOR R$4.997" fake · Poppins/Inter · stock photo.

---

## 9. Gate /anti-ai-visual (rodado antes da entrega)

### 6 Perguntas Bloqueantes
1. Parece IA? → **NÃO** (estética de blueprint de engenharia, fora do padrão de marketing digital)
2. Pessoa comum desconfia de IA? → **NÃO**
3. Poderia ser template do ChatGPT/Canva? → **NÃO** (nenhum template gera "raio-X de funil" carvão+âmbar+Fraunces+mono)
4. Tem algum pecado capital? → **NÃO** (ver tabela)
5. Visual único ou genérico? → **ÚNICO** (conceito meta-prova + blueprint exclusivo deste produto)
6. Acentuação 100% correta PT-BR? → **SIM**

### 10 Pecados Capitais
| # | Pecado | Status | Observação |
|---|--------|--------|------------|
| 1 | Gradientes clichê | ✅ | Só radial de atmosfera + eixo âmbar derivados da paleta; zero roxo→azul |
| 2 | Fontes genéricas | ✅ | Fraunces + Geist + Geist Mono; proibido Inter/Poppins/Montserrat |
| 3 | Layout de template | ✅ | Eixos numerados de altura/densidade variável; split assimétrico; sem hero+3cards |
| 4 | Emojis/ícones genéricos | ✅ | Ícones SVG custom (DNA de planta); zero emoji; zero foguete/lâmpada/alvo |
| 5 | Simetria perfeita | ✅ | Ritmo irregular, eixo-mestre deslocado ao terço esquerdo, blocos assimétricos |
| 6 | Ilustrações 3D infantis | ✅ | Diagramas técnicos vetoriais; zero blob/cartoon/3D |
| 7 | Background chapado | ✅ | Vinheta radial + grain ≤4% + grid blueprint ≤6% (atmosfera de mesa de projeto) |
| 8 | Bordas uniformes | ✅ | Radius variado: CTA assimétrico, blocos cantos vivos+1 arredondado, imagens 0 |
| 9 | Fotos de banco | ✅ | Quase-zero foto; herói é diagrama; foto eventual = duotone editorial tratado |
| 10 | Monocromático sem contraste | ✅ | Tensão carvão + osso + âmbar (+sálvia pontual); acento cromático claro no CTA |

**Score: 0/10 → APROVADO ✅**

---

## 10. Resumo de tokens (handoff rápido ao Arquiteto-Web)

```css
:root{
  /* cores */
  --color-bg:#13161C; --color-bg-elevated:#1B1F27; --color-bg-deep:#0E1116;
  --color-ink:#E8E2D4; --color-ink-muted:#A7A293;
  --color-accent:#C8853F; --color-accent-hover:#D99A52;
  --color-axis:#5C6B7A; --color-success:#7E9B7A;
  --surface-card-border:rgba(232,226,212,.10);
  --surface-axis-line:rgba(92,107,122,.35);
  /* tipografia */
  --font-display:"Fraunces",Georgia,serif;
  --font-body:"Geist","Manrope",system-ui,sans-serif;
  --font-mono:"Geist Mono","Space Mono",ui-monospace,monospace;
  /* superfícies */
  --grad-mesa:radial-gradient(120% 80% at 50% 0%,#1B1F27 0%,#13161C 55%,#0E1116 100%);
  --grad-eixo-ativo:linear-gradient(90deg,rgba(200,133,63,0),#C8853F 50%,rgba(200,133,63,0));
  --shadow-bloco:0 1px 0 rgba(232,226,212,.05) inset,0 24px 60px -28px rgba(0,0,0,.7);
  --shadow-cta:0 10px 30px -8px rgba(200,133,63,.45);
  --space-section:clamp(80px,12vh,160px);
}
```

**Pré-requisitos cumpridos:** briefing (do Maestro) + estratégia (do Estrategista) lidos · Big Idea e mecanismo traduzidos em sistema visual · gate /anti-ai-visual 0/10 · acentuação PT-BR correta · nada inventado (placeholders `[INSERIR DADO REAL]`).

**Próximo passo:** @arquiteto-web recebe estes tokens via *guiar e constrói o HTML/CSS long-form. Depois @otimizador audita CRO.
