---
name: ghl-page-optimizer
description: Use ao pegar um HTML/CSS/JS standalone e otimizá-lo/adaptá-lo para a Caixa de Código Personalizado do GoHighLevel — 7 limitações invioláveis (fontes via @import dentro do <style>, CSS vars em escopo .cc-, prefixo único anti-conflito, JS vanilla em DOMContentLoaded, imagens com URL absoluta, sem position:fixed, formulários CRM-aware) + remoção de casca, responsividade real no iframe, página inteira com múltiplos blocos, performance, especificidade cirúrgica, z-index/overflow/altura do iframe, merge vars, tracking e biblioteca de componentes testáveis. Consumida pelo agente Pixel (squad Operações) quando o destino é o GHL.
argument-hint: "[HTML standalone existente OU tipo de componente/página para adaptar]"
metadata:
  version: 2.0.0
  origin: "consolidação de ghl-adapter (7 limitações + workflow) + ghl-components-library (biblioteca de blocos) em mai/2026 — conflito de @import resolvido, 11 melhorias adicionadas"
  consumed_by: "Pixel (squad Operações) — implementa no GHL o HTML/CSS produzido pelo Arquiteto-Web"
  supersedes: ["ghl-adapter", "ghl-components-library"]
---

# GHL Page Optimizer — Adaptar HTML/CSS/JS para a Caixa de Código do GoHighLevel

Skill operacional consumida pelo **Pixel** (squad Operações). O Arquiteto-Web entrega HTML/CSS/JS standalone, limpo e responsivo. O Pixel pega esse fragmento e o **otimiza para colar na Caixa de Código Personalizado do GHL** sem quebrar.

O ambiente GHL é um **iframe gerenciado por builder proprietário**. Código HTML padrão — que funciona perfeitamente em preview local ou em Vercel/Webflow/WordPress — **quebra silenciosamente no GHL** se não for adaptado. Esta skill é o manual completo para que isso nunca aconteça.

---

## Purpose

Transformar um HTML/CSS/JS auto-suficiente em um **fragmento de bloco GHL perfeito**: respeitando as 7 limitações invioláveis, com a casca removida, responsivo dentro do iframe, performático, sem colisão entre blocos, e pronto para colar em "Custom Code".

## When to Use

- Página/componente vai ser publicada no GoHighLevel.
- "Funcionou no preview mas quebrou no GHL" (fonte sumiu, estilo vazou, JS não rodou, popup cortado, iframe não cresceu).
- Criar componente do zero já compatível com GHL.
- Auditar HTML existente contra as limitações GHL.
- Converter código de outro builder (Elementor, Webflow, Wix, WordPress) para GHL.
- Montar uma **página inteira** com vários blocos custom code coexistindo.

## When NOT to Use

- Destino é Vercel / Webflow / WordPress / Next.js → manter HTML padrão do Arquiteto-Web (não adaptar).
- Precisa de design system global compartilhado entre páginas → GHL não suporta `:root` global confiável; cada bloco é uma ilha.
- Componente exige libs pesadas não carregáveis no bloco (React, Vue, jQuery sem `<script src>` explícito) → reavaliar com o Arquiteto-Web.
- Formulário que precisa cair no CRM do GHL → usar o **bloco nativo de formulário**, não HTML form puro (ver limitação 7).

---

## As 7 Limitações Invioláveis do GHL

Estas 7 regras são a constituição da skill. Toda entrega passa por elas. Violar qualquer uma = bloco quebrado no GHL.

### 1. Fontes — sempre `@import` dentro do `<style>` do bloco

> **REGRA ÚNICA E DEFINITIVA** (resolve o conflito histórico entre as duas skills de origem):
> No GHL, **`@import` dentro do `<style>` do bloco É o caminho confiável** para carregar fontes. O bloco custom code NÃO tem acesso ao `<head>` da página, então `<link rel="stylesheet">` é descartado ou ignorado pelo builder. E confiar apenas no "Google Fonts via configuração nativa do GHL" é frágil — depende de o cliente ter configurado a fonte no tema, o que muitas vezes não aconteceu. A fonte do bloco viaja **junto com o bloco** via `@import`.

- **NUNCA:** `<link href="https://fonts.googleapis.com/...">` (fora do bloco — descartado).
- **NUNCA:** assumir que a fonte já está disponível pela config nativa do GHL.
- **SEMPRE:** `@import url('https://fonts.googleapis.com/css2?family=...&display=swap');` como **primeira linha** dentro do `<style>`.
- **Regra de ouro:** `@import` precisa ser a **primeira declaração** do `<style>` (CSS exige `@import` antes de qualquer regra; senão é ignorado).
- **`display=swap`** sempre, para não bloquear render (evita FOIT e melhora LCP no iframe).
- Em **página inteira**: carregar a fonte **uma única vez**, no primeiro bloco (ver seção "Página inteira").

### 2. CSS Variables — escopo local `.cc-[componente]`, nunca `:root`

- **NUNCA:** `:root { --cor: #X; }` (GHL pode reescrever/isolar `:root`; não propaga confiável entre blocos isolados).
- **SEMPRE:** `.cc-hero { --cor: #X; }` — variáveis vivem no container do componente.
- **Por quê:** cada bloco custom code pode ser renderizado em sub-escopo. Variável global vira indefinida e o estilo colapsa para o fallback.
- Para compartilhar tokens entre blocos da mesma página: **repetir o bloco de variáveis em cada componente** (cópia consciente), não depender de `:root`.

### 3. Prefixo único `.cc-[nome]` em TODAS as classes e IDs

- **NUNCA:** `.container`, `.hero`, `.btn`, `#header`, `.card` (genéricos colidem com o CSS global do GHL).
- **SEMPRE:** `.cc-hero`, `.cc-hero__title`, `.cc-cta-btn`, `#cc-hero-timer`.
- **Convenção:** `.cc-[componente]` no container raiz + BEM-like para filhos: `.cc-[componente]__[elemento]` e `--[modificador]`.
- **Namespacing anti-conflito:** o prefixo `cc-` é o cinto de segurança. Se houver vários blocos na página, cada um ganha um **sufixo de componente distinto** (`.cc-hero`, `.cc-pricing`, `.cc-faq`) para não colidirem entre si (ver seção "Página inteira").

### 4. JavaScript — vanilla, em `DOMContentLoaded`, escopo isolado

- **NUNCA:** `$('.btn')...` (jQuery não garantido) · variáveis globais soltas (`var x = ...` no topo) que colidem com outros blocos.
- **SEMPRE:** vanilla puro, dentro de `document.addEventListener('DOMContentLoaded', ...)` **e** envolto em IIFE `(function(){ ... })();` para não vazar variáveis.
- Selecionar **sempre** via prefixo: `document.querySelector('.cc-hero__cta')`.
- Se precisar de lib (raro): carregar com `<script src="https://...">` **dentro do próprio bloco**, antes do script que a usa.
- **Por quê:** o GHL pode injetar o bloco antes ou depois do DOM pronto; `DOMContentLoaded` garante que os elementos `.cc-` existem. IIFE evita que dois blocos com `var deadline` se sobrescrevam.

### 5. Imagens — sempre URL absoluta (https://)

- **NUNCA:** `<img src="./img/hero.jpg">` ou `src="/assets/hero.jpg">` (o iframe não resolve paths relativos ao domínio pai).
- **SEMPRE:** `<img src="https://cdn.dominio.com/hero.jpg" loading="lazy" alt="...">`.
- Vale também para `background-image: url(...)` no CSS → URL absoluta.
- Hospedar no Media Library do próprio GHL (gera URL absoluta) ou em CDN externo.

### 6. Posicionamento — sem `position: fixed`

- **NUNCA:** `position: fixed` (o iframe bloqueia `fixed`; o elemento gruda na origem do iframe, não da viewport — comportamento quebrado).
- **SEMPRE:** `position: sticky` (barra de CTA que acompanha o scroll) ou `position: relative`.
- `sticky` exige que **nenhum ancestral** tenha `overflow: hidden` (ver seção z-index/overflow).

### 7. Formulários — CRM-aware

- **NUNCA:** assumir que `<form action="/submit">` HTML puro entra no CRM do GHL.
- **SEMPRE:** declarar explicitamente um dos três caminhos:
  1. **Decorativo / visual** — form estilizado sem coleta real (deixar claro no comentário do bloco).
  2. **Bloco nativo GHL** — para captura real no CRM, instruir o uso do widget nativo de formulário do GHL (estilizar via custom code aplicado por cima, não substituir).
  3. **Webhook explícito** — `fetch()` para um endpoint/automação conhecido (só se o destino for fornecido no briefing).
- **Por quê:** integração com contatos/oportunidades do GHL exige o componente nativo. HTML form puro não fala com o CRM.

---

## MELHORIA 1 — Remoção da casca (entregar só o fragmento)

A Caixa de Código Personalizado já vive **dentro** de um documento HTML completo (o builder fornece `<html>`, `<head>`, `<body>`). Colar uma casca duplicada quebra o parsing e pode derrubar o builder.

> **REGRA:** O fragmento entregue contém **apenas** `<style>` + HTML do componente + `<script>` (quando houver). **NUNCA** incluir:
> - `<!DOCTYPE html>`
> - `<html>` / `</html>`
> - `<head>` / `</head>`
> - `<body>` / `</body>`
> - `<meta ...>` (charset, viewport, etc.)
> - `<title>`
> - `<link rel="stylesheet">` (fonte vai por `@import`; ver limitação 1)

**Checklist de remoção da casca:** se o HTML de origem do Arquiteto-Web vier "completo", o Pixel **arranca** tudo isso e mantém só o miolo. O `<meta viewport>` do builder já cobre a responsividade — adicionar outro não faz nada e pode conflitar.

---

## MELHORIA 2 — Responsividade real dentro do iframe

O builder do GHL injeta seu próprio `<meta name="viewport">`. O bloco **herda** esse viewport — então media queries funcionam normalmente, mas há gotchas.

**Padrão obrigatório — mobile-first:**
- Escrever o estilo base para mobile; usar `@media (min-width: ...)` para subir.
- Breakpoints recomendados: `480px` (phone↑), `768px` (tablet), `1024px` (desktop), `1280px` (wide).

**Fluid type com `clamp()`** (evita escada de media queries só para tamanho de fonte):
```css
.cc-hero__title { font-size: clamp(1.75rem, 5vw, 3.5rem); }
.cc-hero__sub   { font-size: clamp(1rem, 2.5vw, 1.25rem); }
```
- Padrão: `clamp(min, preferido-em-vw, max)`. O `vw` é relativo à **largura do iframe**, não da tela — em iframe estreito o `vw` encolhe junto, o que normalmente é o desejado.

**Espaçamento fluido:**
```css
.cc-hero { padding: clamp(2.5rem, 8vw, 6rem) clamp(1rem, 5vw, 3rem); }
```

**Gotcha do viewport no iframe:**
- `100vh` dentro do iframe = altura do **iframe**, não da janela. Para "tela cheia" use `min-height: 100vh` com cautela — em iframe de altura auto, `100vh` pode dar resultado estranho. Prefira `min-height` por conteúdo ou um valor explícito.
- `vw`/`vh` referenciam o iframe. Para largura total real, use `width: 100%` no container raiz, não `100vw` (que pode causar overflow horizontal por causa da scrollbar).
- **Nunca** usar `100vw` em larguras de seção → causa scroll horizontal no mobile. Use `width: 100%`.

**Imagens responsivas:**
```css
.cc-hero__img { max-width: 100%; height: auto; display: block; }
```

---

## MELHORIA 3 — Página inteira vs componente (múltiplos blocos coexistindo)

Uma página de vendas no GHL = **vários blocos custom code empilhados**. Eles compartilham o mesmo documento → cuidados de convivência:

1. **Colisão de prefixos entre blocos:** cada bloco usa um **componente distinto** no prefixo. Hero = `.cc-hero`, preço = `.cc-pricing`, FAQ = `.cc-faq`. Nunca dois blocos com `.cc-section` genérico. O sufixo de componente é o que separa um bloco do outro.
2. **Reset CSS duplicado:** cada bloco traz seu reset **escopado** (`.cc-hero * { box-sizing: border-box; margin: 0; padding: 0; }`). Como é escopado ao container, repetir em cada bloco **não** causa conflito — é seguro e intencional. **Nunca** usar `* { ... }` global (afetaria a página toda do GHL).
3. **`@import` de fonte repetido:** se 5 blocos importarem a mesma fonte, o browser dedupa o download (mesma URL = um request), mas para limpeza e performance, **carregar a fonte uma vez no primeiro bloco** e nos demais apenas referenciar `font-family` (a fonte já estará no documento). Se houver risco do primeiro bloco ser removido/reordenado, manter `@import` em cada bloco é o caminho à prova de falha — o custo é zero (cache do browser).
4. **Ordem de cascade:** blocos renderizam na ordem em que foram adicionados na página. Como tudo é prefixado e escopado, a ordem **não** deve causar vazamento. Se um estilo "sumir", o culpado é quase sempre o CSS global do GHL ganhando por especificidade (ver Melhoria 6), não outro bloco.
5. **JS entre blocos:** cada `<script>` em IIFE. Não compartilhar variáveis globais entre blocos. Se dois blocos precisarem coordenar, usar `window.ccBus = window.ccBus || {}` como namespace único e explícito.

---

## MELHORIA 4 — Performance

1. **Minificar antes de colar:** remover comentários internos, quebras e espaços supérfluos do CSS/JS antes de colar no GHL. Manter **um** comentário-cabeçalho legível (nome do bloco + instruções). Quanto mais leve o bloco, mais rápido o builder processa.
2. **Peso do bloco:** alvo prático < 15 KB por bloco (sem contar imagens). CSS gigante = builder lento e LCP pior.
3. **`loading="lazy"`** em toda `<img>` abaixo da dobra. **Não** usar lazy na imagem do hero (acima da dobra) — isso atrasaria o LCP.
4. **Um bloco de fonte único** (ver Melhoria 3.3) — evita múltiplos downloads de fonte que travam o render.
5. **Impacto em LCP/CLS dentro do iframe:**
   - **LCP:** o maior elemento (geralmente imagem/headline do hero) deve aparecer rápido → fonte com `display=swap`, hero sem lazy, CSS crítico inline no bloco (já é, por natureza).
   - **CLS:** reservar dimensões. Toda imagem com `width`/`height` ou `aspect-ratio` para não "pular" quando carrega. Fonte com `display=swap` pode causar pequeno reflow — minimizar usando `font-size` em `clamp()` estável.
6. **Animações leves:** preferir `transform` e `opacity` (compositadas pela GPU) a animar `width`/`height`/`top` (forçam reflow).

---

## MELHORIA 5 — Especificidade e `!important` cirúrgico

Às vezes o **CSS global do GHL** vence o estilo do bloco mesmo com prefixo (ex.: o tema do GHL aplica `a { color: ... }` ou `button { padding: ... }` com especificidade alta). Escada de soluções, da mais limpa à mais agressiva — **subir só o necessário**:

1. **Aumentar especificidade pelo container:** `.cc-hero .cc-hero__cta { ... }` (duas classes vencem uma).
2. **Encadear o container raiz:** `.cc-hero a.cc-hero__cta { ... }` (classe + tag + ancestral).
3. **`!important` cirúrgico** — só na propriedade exata que o GHL está sobrescrevendo, nunca no bloco inteiro:
   ```css
   .cc-hero__cta { color: #fff !important; } /* GHL força cor de link global */
   ```
4. **Reset defensivo de tags reescritas pelo GHL** no topo do bloco:
   ```css
   .cc-hero a { text-decoration: none; color: inherit; }
   .cc-hero button { font: inherit; border: 0; background: none; cursor: pointer; }
   ```
> **Regra:** `!important` é bisturi, não machado. Aplicar **uma propriedade por vez**, com comentário dizendo o que está vencendo. Se precisar de `!important` em tudo, há erro de prefixo/escopo — revisar antes.

---

## MELHORIA 6 — z-index, overflow e altura do iframe

Três falhas clássicas do GHL e como prevenir:

**Popups/modais cortados:**
- O iframe **recorta** o que vaza dele. Um modal com `position: fixed` não funciona (limitação 6) e, mesmo com `sticky`/`absolute`, pode ser cortado pelos limites do bloco.
- **Solução:** posicionar o overlay/modal como `position: fixed` é proibido → usar um overlay `position: absolute` dentro de um container raiz `position: relative` com **altura suficiente**, OU acionar o popup nativo do GHL. Para "modal de saída" real, preferir o recurso nativo de popup do GHL e estilizá-lo por custom code.
- `z-index` alto (`9999`) **dentro do bloco** resolve sobreposição entre elementos do mesmo bloco, mas **não** faz o conteúdo escapar do iframe.

**Iframe que não cresce (conteúdo cortado embaixo):**
- O bloco custom code é auto-height pela altura do seu conteúdo. Se o conteúdo for posicionado de forma que sai do fluxo (`absolute` sem container com altura, ou `height` fixa menor que o conteúdo), o bloco "corta".
- **Solução:** o container raiz fica no **fluxo normal** (sem `absolute`), sem `height` fixa — deixar a altura ser determinada pelo conteúdo. Elementos `absolute` devem ficar dentro de um pai `relative` que tenha altura própria.

**`sticky` que falha:**
- `position: sticky` **não funciona se qualquer ancestral tiver `overflow: hidden`/`auto`/`scroll`**. O GHL às vezes envolve o bloco em containers com overflow.
- **Solução:** garantir que o container raiz do bloco e seus pais imediatos **não** tenham `overflow` restritivo. Se o sticky não grudar, é quase sempre overflow de ancestral. Como alternativa, usar o recurso de "sticky section" nativo do GHL.

---

## MELHORIA 7 — Variáveis de merge do GHL

O GHL substitui placeholders por dados do contato/conta em runtime. Úteis para personalização:

| Placeholder | Substituído por |
|---|---|
| `{{contact.name}}` | Nome do contato |
| `{{contact.first_name}}` | Primeiro nome |
| `{{contact.email}}` | E-mail |
| `{{contact.phone}}` | Telefone |
| `{{location.name}}` | Nome da conta/negócio |
| `{{custom_values.nome_do_campo}}` | Custom value definido na conta |
| `{{user.name}}` | Nome do usuário/dono |

**Uso seguro:**
```html
<h2 class="cc-hero__hello">Bem-vindo, {{contact.first_name}}!</h2>
```
- Sempre ter **fallback** quando o dado pode estar vazio (contato anônimo): "Bem-vindo!" sem o nome, ou esconder o trecho via JS se vier vazio.
- Merge vars só são resolvidas em contexto onde o GHL conhece o contato (e-mail, página com `?contact_id=`, área logada). Em página fria pública, o placeholder pode aparecer cru → planejar fallback.
- Custom values exigem que o campo exista na conta — confirmar no briefing antes de usar.

---

## MELHORIA 8 — Tracking e pixels dentro do bloco

Quando o briefing pedir rastreamento no bloco (não no nível da página):

**Disparo de evento de conversão em clique de CTA (vanilla):**
```html
<script>
(function(){
  document.addEventListener('DOMContentLoaded', function(){
    var cta = document.querySelector('.cc-hero__cta');
    if(!cta) return;
    cta.addEventListener('click', function(){
      // Google Analytics 4 / gtag
      if (typeof gtag === 'function') {
        gtag('event', 'cta_click', { event_category: 'hero', event_label: 'comprar' });
      }
      // Meta Pixel
      if (typeof fbq === 'function') {
        fbq('track', 'Lead', { content_name: 'hero_cta' });
      }
    });
  });
})();
</script>
```
**Regras:**
- O bloco **assume** que `gtag`/`fbq` foram instalados no `<head>` da página via Tracking Code nativo do GHL (Settings → Tracking Code). O bloco **dispara eventos**, não instala a base do pixel.
- **Sempre** checar `typeof ... === 'function'` antes de chamar — evita erro de console quando o pixel não está carregado.
- Se o briefing exigir instalar a base do pixel via bloco (caso raro), colocar o `<script src>` do pixel **uma vez**, em um único bloco no topo da página — nunca repetido em vários blocos (dispararia PageView duplicado).
- Eventos comuns: `gtag('event', ...)`, `fbq('track', 'Lead'|'Purchase'|'InitiateCheckout', ...)`.

---

## Workflow do Pixel (passo a passo)

1. **Receber input:** HTML standalone do Arquiteto-Web OU tipo de componente/página a criar.
2. **Diagnosticar (se HTML existente):** rodar o checklist das 7 limitações + casca + responsividade. Listar violações por prioridade.
3. **Remover a casca** (Melhoria 1): manter só `<style>` + HTML + `<script>`.
4. **Adaptar as 7 limitações:**
   - Fontes `<link>` → `@import` como 1ª linha do `<style>` (limitação 1).
   - Vars `:root` → `.cc-[componente]` (limitação 2).
   - Prefixar TODAS as classes/IDs com `.cc-[componente]` (limitação 3).
   - JS → vanilla em `DOMContentLoaded` + IIFE (limitação 4).
   - Imagens → URL absoluta + `loading="lazy"` (limitação 5).
   - `position: fixed` → `sticky`/`relative` (limitação 6).
   - Formulário → declarar decorativo / nativo / webhook (limitação 7).
5. **Garantir responsividade** (Melhoria 2): mobile-first, `clamp()`, sem `100vw`.
6. **Se for página inteira** (Melhoria 3): sufixos de componente distintos por bloco; fonte uma vez; resets escopados.
7. **Performance** (Melhoria 4): minificar, lazy abaixo da dobra, reservar dimensões.
8. **Especificidade** (Melhoria 5): subir só onde o GHL vencer; `!important` cirúrgico.
9. **z-index/overflow/altura** (Melhoria 6): validar popups/sticky/altura do iframe.
10. **Merge vars / tracking** (Melhorias 7-8): aplicar só se pedido no briefing, com fallback.
11. **Rodar o GATE de auto-revisão** (checklist final).
12. **Entregar** no Output Format, com instruções de colagem e variáveis customizáveis listadas.

---

## Output Format (padrão estrito)

Todo bloco entregue segue exatamente este formato — fragmento puro, casca removida:

```html
<!-- ==========================================
     [NOME DO COMPONENTE] — v1.0
     Colar em: GHL Builder > Elementos > Custom Code (HTML)
     Prefixo: .cc-[componente]  |  Fonte: via @import (1ª linha)
     ========================================== -->
<style>
  /* 1) IMPORT DE FONTE — sempre a primeira declaração */
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');

  /* 2) VARIÁVEIS — escopo local, nunca :root */
  .cc-hero {
    --cc-primaria: #1A1A1A;
    --cc-cta: #B8865F;
    --cc-fonte: 'Inter', sans-serif;
  }

  /* 3) RESET ESCOPADO — seguro repetir entre blocos */
  .cc-hero * { box-sizing: border-box; margin: 0; padding: 0; }

  /* 4) ESTILOS */
  .cc-hero { ... }
  .cc-hero__title { ... }
  .cc-hero__cta { ... }
</style>

<div class="cc-hero">
  <h1 class="cc-hero__title">Headline</h1>
  <a href="#" class="cc-hero__cta">CTA</a>
</div>

<script>
(function(){
  document.addEventListener('DOMContentLoaded', function(){
    /* vanilla, selecionar por .cc- */
  });
})();
</script>

<!--
COMO USAR NO GHL:
1. Builder → adicionar elemento "Custom Code" (Code/HTML).
2. Colar TODO o bloco acima (style + html + script).
3. [Instruções específicas do componente]

VARIÁVEIS CUSTOMIZÁVEIS:
- --cc-primaria: cor de fundo/base
- --cc-cta: cor do botão
- --cc-fonte: família tipográfica
-->
```

---

## Tabela de componentes suportados

| Tipo | Mecanismo compatível GHL |
|---|---|
| `hero` | Seção com headline, sub, CTA, fluid type |
| `timer` | Contador regressivo — vanilla JS + `Date()` + `setInterval`/`setTimeout`, IIFE |
| `testimonials` | Carrossel CSS `scroll-snap` (sem Swiper) |
| `pricing` | Caixa/tabela de preço com lista de itens |
| `faq` | Accordion `<details>/<summary>` nativo |
| `video` | Embed responsivo (iframe `aspect-ratio`) YouTube/Vimeo/Wistia |
| `form-styled` | Form decorativo (NÃO CRM — para CRM, bloco nativo GHL) |
| `popup` | Modal `absolute` em container `relative` ou popup nativo do GHL |
| `sticky-cta` | Barra de CTA `position: sticky` (nunca fixed) |
| `progress` | Barra animada via CSS `@keyframes` |
| `social-proof` | Contador animado vanilla + `IntersectionObserver` |
| `ribbon` | Badge de oferta no canto (absolute dentro de relative) |
| `accordion` | `<details>/<summary>` com `cursor: pointer` |
| `scroll-snap` | Carrossel horizontal touch-friendly |

---

## Workarounds — receitas para problemas comuns

| Problema | Solução compatível GHL |
|---|---|
| Animação de entrada | CSS `@keyframes` (sem GSAP) — animar `transform`/`opacity` |
| Contador regressivo | Vanilla `setInterval` + `Date()`, IIFE, IDs prefixados |
| Sticky bar não gruda | `position: sticky; top: 0;` + remover `overflow` de ancestrais |
| Vídeo background | Iframe responsivo + `pointer-events: none` |
| Carrossel | CSS `scroll-snap-type: x mandatory` (sem lib) |
| Accordion FAQ | `<details>/<summary>` nativo |
| Dark/light mode | `@media (prefers-color-scheme: dark)` dentro do bloco |
| Loading skeleton | CSS animation com `linear-gradient` |
| Form validation visual | HTML5 nativo (`required`, `pattern`) + CSS `:invalid` |
| Scroll reveal | `IntersectionObserver` vanilla (não scroll listener) |
| Fonte não aparece | `@import` como **1ª linha** do `<style>` + `display=swap` |
| Estilo vaza/some | Prefixo `.cc-` em tudo + reset escopado, não `*` global |
| Popup cortado | Overlay `absolute` em raiz `relative` ou popup nativo |
| Iframe não cresce | Raiz no fluxo normal, sem `height` fixa nem `absolute` solto |
| GHL vence o estilo | Subir especificidade; `!important` cirúrgico na propriedade |

---

## Biblioteca de blocos prontos (testáveis)

Blocos consolidados, **já no padrão da skill** (prefixo `.cc-`, vars locais, sem casca, `@import` na 1ª linha quando há fonte). Trocar cores/copy via variáveis.

### Bloco A — Hero

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');
  .cc-hero {
    --cc-bg1:#1a1a2e; --cc-bg2:#0f3460; --cc-cta:#FF6B35; --cc-txt:#fff;
    --cc-fonte:'Inter',sans-serif;
    background:linear-gradient(135deg,var(--cc-bg1),var(--cc-bg2));
    padding:clamp(3rem,8vw,5rem) clamp(1rem,5vw,1.5rem); text-align:center; font-family:var(--cc-fonte);
  }
  .cc-hero *{box-sizing:border-box;margin:0;padding:0;}
  .cc-hero__badge{display:inline-block;background:rgba(255,107,53,.15);border:1px solid var(--cc-cta);color:var(--cc-cta);padding:6px 16px;border-radius:100px;font-size:13px;font-weight:600;letter-spacing:1px;text-transform:uppercase;margin-bottom:24px;}
  .cc-hero__title{color:var(--cc-txt);font-size:clamp(1.75rem,5vw,3.5rem);font-weight:800;line-height:1.15;margin:0 auto 20px;max-width:800px;}
  .cc-hero__title span{color:var(--cc-cta);}
  .cc-hero__sub{color:rgba(255,255,255,.75);font-size:clamp(1rem,2.5vw,1.25rem);max-width:600px;margin:0 auto 40px;line-height:1.6;}
  .cc-hero__cta{display:inline-block;background:var(--cc-cta);color:var(--cc-txt);padding:18px 48px;border-radius:8px;font-size:18px;font-weight:700;text-decoration:none;cursor:pointer;transition:transform .2s,box-shadow .2s;box-shadow:0 4px 20px rgba(255,107,53,.4);}
  .cc-hero__cta:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(255,107,53,.5);}
  .cc-hero__trust{margin-top:20px;color:rgba(255,255,255,.5);font-size:13px;}
</style>
<div class="cc-hero">
  <div class="cc-hero__badge">NOVO</div>
  <h1 class="cc-hero__title">Seu título principal com <span>destaque</span></h1>
  <p class="cc-hero__sub">Sub-headline que expande a promessa e fala com o avatar.</p>
  <a href="#oferta" class="cc-hero__cta">Quero começar agora</a>
  <p class="cc-hero__trust">Acesso imediato · Garantia de 7 dias · Sem fidelidade</p>
</div>
```

### Bloco B — Timer/Contador regressivo

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@600;900&display=swap');
  .cc-timer{--cc-acc:#FF4444;--cc-bg:#1a1a2e;background:var(--cc-bg);padding:20px;text-align:center;border-top:3px solid var(--cc-acc);font-family:'Inter',sans-serif;}
  .cc-timer *{box-sizing:border-box;margin:0;padding:0;}
  .cc-timer__msg{color:var(--cc-acc);font-size:14px;font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:12px;}
  .cc-timer__digits{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;}
  .cc-timer__num{background:var(--cc-acc);color:#fff;font-size:clamp(1.75rem,5vw,3rem);font-weight:900;padding:8px 16px;border-radius:8px;min-width:60px;display:block;}
  .cc-timer__label{color:rgba(255,255,255,.6);font-size:11px;margin-top:4px;}
  .cc-timer__sep{color:var(--cc-acc);font-size:36px;font-weight:900;line-height:1.5;padding:0 4px;}
</style>
<div class="cc-timer">
  <p class="cc-timer__msg">A oferta expira em:</p>
  <div class="cc-timer__digits">
    <div><span class="cc-timer__num" id="cc-timer-h">00</span><div class="cc-timer__label">HORAS</div></div>
    <span class="cc-timer__sep">:</span>
    <div><span class="cc-timer__num" id="cc-timer-m">00</span><div class="cc-timer__label">MIN</div></div>
    <span class="cc-timer__sep">:</span>
    <div><span class="cc-timer__num" id="cc-timer-s">00</span><div class="cc-timer__label">SEG</div></div>
  </div>
</div>
<script>
(function(){
  document.addEventListener('DOMContentLoaded',function(){
    var deadline=new Date(); deadline.setHours(deadline.getHours()+24); // horas até expirar
    var h=document.getElementById('cc-timer-h'),m=document.getElementById('cc-timer-m'),s=document.getElementById('cc-timer-s');
    if(!h)return;
    function pad(n){return String(n).padStart(2,'0');}
    function tick(){
      var t=deadline-new Date().getTime();
      if(t<0){h.textContent=m.textContent=s.textContent='00';return;}
      h.textContent=pad(Math.floor(t/3600000));
      m.textContent=pad(Math.floor((t%3600000)/60000));
      s.textContent=pad(Math.floor((t%60000)/1000));
      setTimeout(tick,1000);
    }
    tick();
  });
})();
</script>
```

### Bloco C — Social Proof (números)

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;800&display=swap');
  .cc-proof{--cc-bg:#f8f9fa;--cc-txt:#212529;--cc-mut:#6c757d;background:var(--cc-bg);padding:32px 20px;text-align:center;border-top:1px solid #e9ecef;border-bottom:1px solid #e9ecef;font-family:'Inter',sans-serif;}
  .cc-proof *{box-sizing:border-box;margin:0;padding:0;}
  .cc-proof__label{font-size:13px;color:var(--cc-mut);text-transform:uppercase;letter-spacing:1px;margin-bottom:24px;}
  .cc-proof__stats{display:flex;justify-content:center;gap:40px;flex-wrap:wrap;}
  .cc-proof__num{font-size:clamp(1.75rem,4vw,2.5rem);font-weight:800;color:var(--cc-txt);}
  .cc-proof__desc{font-size:13px;color:var(--cc-mut);}
</style>
<div class="cc-proof">
  <p class="cc-proof__label">Resultados comprovados</p>
  <div class="cc-proof__stats">
    <div><div class="cc-proof__num">+2.000</div><div class="cc-proof__desc">Alunos</div></div>
    <div><div class="cc-proof__num">97%</div><div class="cc-proof__desc">Aprovação</div></div>
    <div><div class="cc-proof__num">4,9</div><div class="cc-proof__desc">Avaliação média</div></div>
  </div>
</div>
```
> Lembrete constitucional: **nunca inventar números**. Preencher com dados reais fornecidos no briefing; placeholders só em exemplo.

### Bloco D — Price Box

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
  .cc-price{--cc-acc:#FF6B35;--cc-ok:#388E3C;--cc-txt:#212121;--cc-mut:#9e9e9e;max-width:480px;margin:0 auto;background:linear-gradient(145deg,#fff,#f8f9fa);border:2px solid var(--cc-acc);border-radius:16px;padding:40px 32px;text-align:center;box-shadow:0 8px 40px rgba(0,0,0,.12);font-family:'Inter',sans-serif;}
  .cc-price *{box-sizing:border-box;margin:0;padding:0;}
  .cc-price__plan{font-size:13px;font-weight:700;text-transform:uppercase;letter-spacing:2px;color:var(--cc-acc);margin-bottom:16px;}
  .cc-price__old{font-size:16px;color:var(--cc-mut);text-decoration:line-through;margin-bottom:4px;}
  .cc-price__val{font-size:clamp(2.5rem,8vw,4rem);font-weight:900;color:var(--cc-txt);line-height:1;}
  .cc-price__val sup{font-size:24px;vertical-align:top;}
  .cc-price__inst{color:var(--cc-ok);font-size:15px;font-weight:600;margin:12px 0 24px;}
  .cc-price__items{text-align:left;list-style:none;margin:0 0 28px;}
  .cc-price__items li{padding:6px 0;color:#424242;font-size:15px;}
  .cc-price__items li::before{content:"\2713 ";color:var(--cc-ok);font-weight:700;}
  .cc-price__buy{display:block;width:100%;background:var(--cc-acc);color:#fff;padding:18px;border-radius:8px;font-size:18px;font-weight:700;text-decoration:none;cursor:pointer;box-shadow:0 4px 16px rgba(255,107,53,.4);}
  .cc-price__guar{margin-top:16px;font-size:12px;color:var(--cc-mut);}
</style>
<div class="cc-price">
  <div class="cc-price__plan">Oferta especial</div>
  <div class="cc-price__old">De R$ 997</div>
  <div class="cc-price__val"><sup>R$</sup>497</div>
  <div class="cc-price__inst">ou 12x de R$ 49,70</div>
  <ul class="cc-price__items">
    <li>Acesso vitalício</li>
    <li>Comunidade exclusiva</li>
    <li>Suporte por 90 dias</li>
  </ul>
  <a href="#checkout" class="cc-price__buy">Garantir minha vaga</a>
  <p class="cc-price__guar">Pagamento 100% seguro · Garantia de 7 dias</p>
</div>
```

### Bloco E — FAQ (accordion nativo)

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
  .cc-faq{--cc-txt:#1a1a2e;--cc-bd:#e9ecef;max-width:720px;margin:0 auto;padding:clamp(2rem,6vw,3rem) clamp(1rem,5vw,1.5rem);font-family:'Inter',sans-serif;}
  .cc-faq *{box-sizing:border-box;margin:0;padding:0;}
  .cc-faq__h{font-size:clamp(1.5rem,4vw,2rem);font-weight:700;color:var(--cc-txt);text-align:center;margin-bottom:24px;}
  .cc-faq__item{border-bottom:1px solid var(--cc-bd);}
  .cc-faq__item summary{list-style:none;cursor:pointer;padding:18px 0;font-weight:600;color:var(--cc-txt);display:flex;justify-content:space-between;align-items:center;gap:12px;}
  .cc-faq__item summary::-webkit-details-marker{display:none;}
  .cc-faq__item summary::after{content:"+";font-size:24px;font-weight:400;transition:transform .2s;}
  .cc-faq__item[open] summary::after{content:"\2212";}
  .cc-faq__a{padding:0 0 18px;color:#555;line-height:1.6;}
</style>
<div class="cc-faq">
  <h2 class="cc-faq__h">Perguntas frequentes</h2>
  <details class="cc-faq__item"><summary>Como funciona o acesso?</summary><p class="cc-faq__a">Resposta clara e direta aqui.</p></details>
  <details class="cc-faq__item"><summary>Tem garantia?</summary><p class="cc-faq__a">Resposta clara e direta aqui.</p></details>
  <details class="cc-faq__item"><summary>Posso parcelar?</summary><p class="cc-faq__a">Resposta clara e direta aqui.</p></details>
</div>
```

### Bloco F — Sticky CTA (nunca fixed)

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@600;700&display=swap');
  .cc-sticky{--cc-cta:#FF6B35;--cc-bg:#1a1a2e;position:sticky;top:0;z-index:9999;background:var(--cc-bg);padding:12px 16px;display:flex;justify-content:center;align-items:center;gap:16px;flex-wrap:wrap;font-family:'Inter',sans-serif;}
  .cc-sticky *{box-sizing:border-box;margin:0;padding:0;}
  .cc-sticky__txt{color:#fff;font-size:clamp(.875rem,2.5vw,1rem);font-weight:600;}
  .cc-sticky__cta{background:var(--cc-cta);color:#fff;padding:10px 24px;border-radius:6px;font-weight:700;text-decoration:none;white-space:nowrap;}
</style>
<div class="cc-sticky">
  <span class="cc-sticky__txt">Oferta por tempo limitado</span>
  <a href="#oferta" class="cc-sticky__cta">Garantir agora</a>
</div>
<!-- IMPORTANTE: nenhum ancestral deste bloco pode ter overflow:hidden, ou o sticky não gruda. -->
```

### Bloco G — Carrossel scroll-snap

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');
  .cc-carousel{--cc-card:#fff;--cc-bd:#e9ecef;padding:clamp(2rem,6vw,3rem) 0;font-family:'Inter',sans-serif;}
  .cc-carousel *{box-sizing:border-box;margin:0;padding:0;}
  .cc-carousel__track{display:flex;gap:16px;overflow-x:auto;scroll-snap-type:x mandatory;-webkit-overflow-scrolling:touch;padding:0 clamp(1rem,5vw,1.5rem);scrollbar-width:none;}
  .cc-carousel__track::-webkit-scrollbar{display:none;}
  .cc-carousel__card{scroll-snap-align:center;flex:0 0 85%;max-width:340px;background:var(--cc-card);border:1px solid var(--cc-bd);border-radius:12px;padding:24px;}
  .cc-carousel__quote{color:#333;line-height:1.6;font-size:15px;margin-bottom:12px;}
  .cc-carousel__name{font-weight:700;color:#1a1a2e;font-size:14px;}
  @media(min-width:768px){.cc-carousel__card{flex:0 0 45%;}}
  @media(min-width:1024px){.cc-carousel__card{flex:0 0 31%;}}
</style>
<div class="cc-carousel">
  <div class="cc-carousel__track">
    <div class="cc-carousel__card"><p class="cc-carousel__quote">Depoimento real fornecido no briefing.</p><p class="cc-carousel__name">Nome do cliente</p></div>
    <div class="cc-carousel__card"><p class="cc-carousel__quote">Depoimento real fornecido no briefing.</p><p class="cc-carousel__name">Nome do cliente</p></div>
    <div class="cc-carousel__card"><p class="cc-carousel__quote">Depoimento real fornecido no briefing.</p><p class="cc-carousel__name">Nome do cliente</p></div>
  </div>
</div>
```

### Bloco H — Popup (overlay sem fixed)

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');
  .cc-popup{position:relative;font-family:'Inter',sans-serif;}
  .cc-popup *{box-sizing:border-box;margin:0;padding:0;}
  .cc-popup__overlay{position:absolute;inset:0;background:rgba(0,0,0,.6);display:none;align-items:center;justify-content:center;z-index:9999;padding:16px;min-height:60vh;}
  .cc-popup__overlay.cc-is-open{display:flex;}
  .cc-popup__box{background:#fff;border-radius:16px;padding:clamp(1.5rem,5vw,2.5rem);max-width:420px;width:100%;text-align:center;position:relative;}
  .cc-popup__close{position:absolute;top:12px;right:16px;background:none;border:0;font-size:24px;cursor:pointer;color:#999;}
  .cc-popup__cta{display:inline-block;margin-top:16px;background:#FF6B35;color:#fff;padding:14px 32px;border-radius:8px;font-weight:700;text-decoration:none;cursor:pointer;}
  .cc-popup__trigger{background:#1a1a2e;color:#fff;padding:14px 28px;border:0;border-radius:8px;font-weight:700;cursor:pointer;}
</style>
<div class="cc-popup">
  <button class="cc-popup__trigger" type="button">Abrir oferta</button>
  <div class="cc-popup__overlay" id="cc-popup-overlay">
    <div class="cc-popup__box">
      <button class="cc-popup__close" type="button" aria-label="Fechar">&times;</button>
      <h3>Oferta exclusiva</h3>
      <p>Texto curto e direto da oferta.</p>
      <a href="#oferta" class="cc-popup__cta">Quero aproveitar</a>
    </div>
  </div>
</div>
<script>
(function(){
  document.addEventListener('DOMContentLoaded',function(){
    var root=document.querySelector('.cc-popup'); if(!root)return;
    var ov=root.querySelector('#cc-popup-overlay');
    var open=root.querySelector('.cc-popup__trigger');
    var close=root.querySelector('.cc-popup__close');
    if(open)open.addEventListener('click',function(){ov.classList.add('cc-is-open');});
    if(close)close.addEventListener('click',function(){ov.classList.remove('cc-is-open');});
    ov.addEventListener('click',function(e){if(e.target===ov)ov.classList.remove('cc-is-open');});
  });
})();
</script>
<!-- NOTA: popup real "de saída"/full-screen → preferir o recurso nativo de popup do GHL.
     Este overlay é absolute dentro do bloco (fixed é proibido) e fica contido na altura do bloco. -->
```

---

## GATE de auto-revisão (checklist binário — rodar antes de entregar)

```
LIMITAÇÕES (7)
[ ] Fonte via @import como PRIMEIRA linha do <style> (+ display=swap), sem <link>
[ ] CSS vars em .cc-[componente], nunca :root
[ ] Prefixo .cc-[componente] em TODAS as classes e IDs
[ ] JS vanilla, em DOMContentLoaded, envolto em IIFE, selecionando por .cc-
[ ] Imagens com URL absoluta (https://) + loading="lazy" abaixo da dobra
[ ] Zero position: fixed (apenas sticky/relative/absolute)
[ ] Formulário declarado: decorativo | bloco nativo GHL | webhook

ESTRUTURA E QUALIDADE
[ ] Casca removida: sem DOCTYPE/html/head/body/meta/title/link
[ ] Reset escopado (.cc-x *), nunca * global
[ ] Mobile-first com clamp() para type/spacing; sem 100vw em larguras
[ ] Página inteira: sufixos de componente distintos por bloco
[ ] Minificado/leve (< ~15KB CSS+JS por bloco); dimensões reservadas (anti-CLS)
[ ] Especificidade resolvida pelo prefixo; !important só cirúrgico (se houver)
[ ] sticky sem overflow:hidden em ancestrais; popup contido; iframe cresce com conteúdo
[ ] Merge vars com fallback (se usadas); tracking com typeof-guard (se usado)
[ ] Comentário de colagem + variáveis customizáveis listadas
[ ] Acentuação PT-BR correta em todo texto visível
[ ] Zero dado/depoimento/número inventado (apenas o do briefing)
```

---

## Examples

### Example 1 — Adaptar hero standalone do Arquiteto-Web → bloco GHL

**Input** (HTML padrão, casca completa, recebido do Arquiteto-Web):
```html
<!DOCTYPE html><html><head>
<meta name="viewport" content="width=device-width">
<link href="https://fonts.googleapis.com/css2?family=Inter" rel="stylesheet">
<style>:root{--accent:#FF6B35}.hero{padding:80px}.title{font-size:48px}.btn{background:var(--accent)}</style>
</head><body>
<section class="hero"><h1 class="title">Headline</h1><a href="#" class="btn">Comprar</a></section>
</body></html>
```

**Output** (fragmento GHL — casca removida, 7 limitações aplicadas):
```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@800&display=swap');
  .cc-hero{--cc-accent:#FF6B35;--cc-fonte:'Inter',sans-serif;}
  .cc-hero *{box-sizing:border-box;margin:0;padding:0;}
  .cc-hero{padding:clamp(3rem,8vw,5rem) clamp(1rem,5vw,1.5rem);text-align:center;font-family:var(--cc-fonte);}
  .cc-hero__title{font-size:clamp(2rem,5vw,3rem);font-weight:800;margin-bottom:24px;}
  .cc-hero__cta{display:inline-block;background:var(--cc-accent);color:#fff;padding:16px 40px;border-radius:8px;text-decoration:none;font-weight:700;}
</style>
<section class="cc-hero">
  <h1 class="cc-hero__title">Headline</h1>
  <a href="#oferta" class="cc-hero__cta">Garantir minha vaga</a>
</section>
```
**Mudanças:** casca removida · `<link>`→`@import` 1ª linha · `:root`→`.cc-hero` · `.hero/.title/.btn`→`.cc-hero/.cc-hero__title/.cc-hero__cta` · reset escopado · `48px`→`clamp()` fluido.

### Example 2 — Auditoria de bloco que "quebrou no GHL"

**Input:** "Colei meu hero no GHL e a fonte sumiu, o botão ficou azul e o sticky não gruda."

**Output:**
```
AUDITORIA GHL — Hero
[P0] Fonte: usando <link> no head → some no GHL. Corrigir: @import 1ª linha do <style> + display=swap.
[P0] Botão azul: CSS global do GHL (a{color}) vence .cc-hero__cta. Corrigir: .cc-hero a.cc-hero__cta{color:#fff !important} (cirúrgico).
[P1] Sticky não gruda: ancestral com overflow:hidden. Corrigir: remover overflow do wrapper, ou usar sticky-section nativo.
[P1] Vars em :root → não propagam. Mover para .cc-hero.
[OK] JS vanilla · sem position:fixed.
Score: 3/7 dimensões com problema. Ordem: fonte → cor → sticky → vars.
```

### Example 3 — Página inteira (3 blocos)

**Input:** "Monta a página: hero + preço + FAQ, tudo no GHL."

**Output (resumo da entrega):** 3 blocos custom code separados, cada um colado em seu próprio elemento Custom Code, na ordem hero → preço → FAQ. Prefixos distintos (`.cc-hero`, `.cc-price`, `.cc-faq`) evitam colisão. `@import` da fonte no **primeiro bloco** (hero); preço e FAQ só referenciam `font-family` (browser cacheia). Cada bloco com reset escopado próprio. Sem `:root`, sem casca, sem `100vw`. (Blocos A, D e E da biblioteca como base.)

---

## Anti-padrões (never_do)

- ❌ Entregar com `<!DOCTYPE>`/`<html>`/`<head>`/`<body>`/`<meta>`/`<link>` — casca proibida.
- ❌ `<link rel="stylesheet">` para fonte — descartado pelo GHL (use `@import`).
- ❌ `:root { ... }` para tokens — não propaga; use `.cc-[componente]`.
- ❌ Classes/IDs genéricos (`.hero`, `.btn`, `#header`) — colidem com o GHL.
- ❌ `position: fixed` — quebra no iframe.
- ❌ `* { ... }` global, ou JS com `var` global solto — vaza entre blocos.
- ❌ `100vw` em largura de seção — scroll horizontal no mobile.
- ❌ `!important` no bloco inteiro — só cirúrgico, propriedade a propriedade.
- ❌ Assumir que `<form>` HTML cai no CRM — declarar caminho explícito.
- ❌ Inventar números/depoimentos/cases — só dados do briefing.

---

## Red-flags no input (sinalizar antes de adaptar)

- Input traz casca HTML completa → avisar que vai remover (Melhoria 1).
- Pedem fonte "que já está no tema do GHL" → ainda assim incluir `@import` (limitação 1).
- Pedem modal de saída full-screen → recomendar popup nativo do GHL (Melhoria 6).
- Form precisa coletar leads → exigir bloco nativo do GHL ou webhook (limitação 7).
- Pedem pixel "instalado no bloco" → preferir Tracking Code nativo; bloco só dispara eventos (Melhoria 8).
- Vários blocos com mesmo prefixo → forçar sufixos distintos (Melhoria 3).

---

## Integração e handoffs

- **Recebe de:** Arquiteto-Web (HTML/CSS/JS standalone responsivo) → Pixel adapta para GHL.
- **Tier/dono:** Pixel é o **único** dono da implementação no GHL (squad Operações, sob o Gerente de Operações). O Arquiteto-Web NÃO publica no GHL; ele constrói o HTML.
- **Sinergias:** consultar `anti-ai-visual` (qualidade visual antes), `conversion-patterns.md` (padrões de seção), `email-html-patterns.md` (para e-mail GHL: table layout + CSS inline, sem grid/flex — domínio distinto desta skill, que cobre páginas).
- **Devolve ao Gerente de Operações:** blocos prontos + instruções de colagem + lista de variáveis customizáveis + (se página inteira) ordem de colagem dos blocos.

---

## Notes

- **Esta skill consolida e substitui `ghl-adapter` e `ghl-components-library`** (mai/2026). Conflito do `@import` resolvido em favor de **`@import` dentro do `<style>` do bloco** como caminho confiável (a antiga components-library afirmava o contrário e usava `:root` global — ambos incorretos para o ambiente real do GHL).
- **E-mail é outro domínio:** para HTML de e-mail no GHL, usar table layout + CSS inline (sem grid/flexbox) — ver `email-html-patterns.md`. Esta skill cobre **páginas** (custom code box), não e-mail.
- **Acentuação 100% correta em PT-BR** em todo texto visível dos blocos.
</content>
</invoke>
