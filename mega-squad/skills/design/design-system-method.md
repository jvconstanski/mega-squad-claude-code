# Design System Method

Metodologia para criar e manter design systems reutilizáveis em projetos de funil de vendas. Garante consistência visual entre landing pages, emails, criativos e materiais.

---

## O que é um Design System para Funil

Um design system para funil NÃO é o mesmo que um design system de produto (como Material Design). É mais enxuto e focado em:
- Conversão (não usabilidade de app)
- Consistência entre peças de marketing (não entre telas de software)
- Velocidade de produção (não escalabilidade de código)

### Componentes obrigatórios
1. Paleta de cores (com uso definido)
2. Tipografia (com hierarquia)
3. Spacing scale
4. Componentes de conversão (CTAs, cards, testimonials)
5. CSS variables (para compartilhar entre peças)

### Componentes opcionais
6. Iconografia
7. Padrões de imagem (estilo fotográfico)
8. Animações e transições
9. Dark mode

---

## Paleta de Cores

### Estrutura mínima (6 cores)

```
PRIMARY        → CTAs, links, destaques principais
SECONDARY      → Seções alternadas, backgrounds de apoio
ACCENT         → Urgência, badges, alertas, elementos de destaque
NEUTRAL-900    → Texto principal (nunca #000000 puro — usar #1A1A2E ou similar)
NEUTRAL-400    → Texto secundário, labels, placeholders
NEUTRAL-100    → Background geral, áreas de respiro
WHITE (#FFFFFF)→ Cards, modais, backgrounds de conteúdo
```

### Regra 60-30-10
- 60% neutros (backgrounds, texto)
- 30% primary/secondary (seções, headers, elementos de marca)
- 10% accent (CTAs, badges, urgência)

### Contraste obrigatório
- Texto normal em fundo: >= 4.5:1 (WCAG AA)
- Texto grande (24px+) em fundo: >= 3:1
- Botão CTA contra fundo da seção: >= 3:1

### CSS Variables
```css
:root {
  /* Cores */
  --color-primary: #2563EB;
  --color-primary-hover: #1D4ED8;
  --color-secondary: #F0F4FF;
  --color-accent: #E63946;
  --color-accent-hover: #D62839;
  --color-success: #16A34A;
  --color-warning: #F59E0B;
  --color-neutral-900: #1A1A2E;
  --color-neutral-700: #374151;
  --color-neutral-400: #9CA3AF;
  --color-neutral-200: #E5E7EB;
  --color-neutral-100: #F3F4F6;
  --color-white: #FFFFFF;
}
```

---

## Tipografia

### Estrutura mínima (2 fontes)

```
HEADLINE FONT  → Personalidade da marca (Poppins, Montserrat, Playfair Display)
BODY FONT      → Legibilidade máxima (Inter, Open Sans, Source Sans Pro)
```

### Hierarquia completa

| Nível | Uso | Desktop | Mobile | Weight | Line-height |
|-------|-----|---------|--------|--------|-------------|
| H1 | Headline principal | 48px | 32px | Bold (700) | 1.1 |
| H2 | Títulos de seção | 36px | 28px | Bold (700) | 1.2 |
| H3 | Subtítulos | 24px | 22px | Semibold (600) | 1.3 |
| H4 | Labels de seção | 20px | 18px | Semibold (600) | 1.3 |
| Body | Texto principal | 18px | 16px | Regular (400) | 1.6 |
| Body SM | Texto secundário | 16px | 14px | Regular (400) | 1.5 |
| Caption | Notas, disclaimers | 14px | 13px | Regular (400) | 1.4 |
| CTA | Texto de botão | 18px | 16px | Bold (700) | 1.2 |
| Overline | Labels, categorias | 12px | 11px | Bold (700) | 1.4 |

### CSS Variables
```css
:root {
  /* Tipografia */
  --font-headline: 'Poppins', sans-serif;
  --font-body: 'Inter', sans-serif;

  --text-h1: 700 48px/1.1 var(--font-headline);
  --text-h2: 700 36px/1.2 var(--font-headline);
  --text-h3: 600 24px/1.3 var(--font-headline);
  --text-body: 400 18px/1.6 var(--font-body);
  --text-body-sm: 400 16px/1.5 var(--font-body);
  --text-caption: 400 14px/1.4 var(--font-body);
  --text-cta: 700 18px/1.2 var(--font-headline);
}
```

---

## Spacing Scale

Base: 4px. Multiplica por 2 a cada step.

| Token | Valor | Uso |
|-------|-------|-----|
| --space-1 | 4px | Gap mínimo, ícone-texto |
| --space-2 | 8px | Padding interno de badges |
| --space-3 | 12px | Gap entre itens de lista |
| --space-4 | 16px | Padding de cards, margem mobile |
| --space-6 | 24px | Gap entre elementos de seção |
| --space-8 | 32px | Padding de seção interno |
| --space-12 | 48px | Gap entre seções |
| --space-16 | 64px | Padding vertical de seção |
| --space-24 | 96px | Separação entre blocos maiores |

### CSS Variables
```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-24: 96px;
}
```

---

## Componentes de Conversão

### Botão CTA Primário
```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 14px 32px;
  background-color: var(--color-accent);
  color: var(--color-white);
  font: var(--text-cta);
  border: none;
  border-radius: 6px;
  cursor: pointer;
  text-decoration: none;
  transition: background-color 200ms ease, transform 200ms ease;
  min-height: 48px;
}
.btn-primary:hover {
  background-color: var(--color-accent-hover);
  transform: translateY(-1px);
}
.btn-primary:focus-visible {
  outline: 3px solid var(--color-accent);
  outline-offset: 2px;
}
```

### Botão CTA Secundário
```css
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 14px 32px;
  background-color: transparent;
  color: var(--color-primary);
  font: var(--text-cta);
  border: 2px solid var(--color-primary);
  border-radius: 6px;
  cursor: pointer;
  text-decoration: none;
  transition: all 200ms ease;
  min-height: 48px;
}
.btn-secondary:hover {
  background-color: var(--color-primary);
  color: var(--color-white);
}
```

### Card de Depoimento
```
Estrutura:
┌──────────────────────────────┐
│  "Texto do depoimento aqui   │
│   com resultado específico"   │
│                               │
│  [foto] Nome Sobrenome        │
│         Cargo / Empresa       │
│         ★★★★★                 │
└──────────────────────────────┘

CSS: bg-white, shadow-md, rounded-lg, padding var(--space-8)
Foto: 48px circular, border 2px primary
```

### Badge de Urgência
```css
.badge-urgency {
  display: inline-block;
  padding: 4px 12px;
  background-color: var(--color-accent);
  color: var(--color-white);
  font-size: 13px;
  font-weight: 700;
  border-radius: 100px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
```

### Seção de Garantia
```
Estrutura:
┌──────────────────────────────────────┐
│  [ícone escudo]                       │
│  Garantia Incondicional de X Dias     │
│  Texto explicando a garantia e como   │
│  funciona a devolução.                │
└──────────────────────────────────────┘

CSS: bg neutral-100, border 1px neutral-200, rounded-lg, padding var(--space-8)
Ícone: SVG de escudo/check em cor success
```

---

## Efeitos e Decoração

### Shadows
```css
:root {
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.07);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.1);
}
```

### Border Radius
```css
:root {
  --radius-sm: 4px;   /* inputs, badges pequenos */
  --radius-md: 8px;   /* cards, botões */
  --radius-lg: 12px;  /* seções, modais */
  --radius-xl: 16px;  /* cards grandes, hero sections */
  --radius-full: 9999px; /* pills, avatares */
}
```

### Transições
```css
:root {
  --transition-fast: 150ms ease;
  --transition-base: 200ms ease;
  --transition-slow: 300ms ease;
}
```

---

## Como Aplicar entre Peças

### Landing Page → usa CSS variables direto
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;700&family=Inter:wght@400;500&display=swap" rel="stylesheet">
<style>:root { /* todas as variables */ }</style>
```

### Email → converte para inline
- Substituir var(--color-primary) pelo valor HEX literal
- Substituir var(--font-headline) por "Arial, sans-serif" (web fonts não funcionam)
- Manter a hierarquia de tamanhos (converter para px inline)

### Criativos → converte para spec visual
- Cores: listar HEX para o designer/prompter
- Fontes: usar as mesmas (ou o mais próximo disponível na ferramenta)
- Manter proporções e hierarquia

### PDF/Slides → converte para o formato da ferramenta
- Cores: RGB para reportlab, HEX para python-pptx
- Fontes: baixar .ttf do Google Fonts e embedar

---

## Checklist de Design System

Antes de começar a criar peças, validar:

- [ ] Paleta definida com 6+ cores e uso de cada uma
- [ ] Contraste testado (texto sobre fundos)
- [ ] 2 fontes selecionadas com hierarquia de 8+ níveis
- [ ] Spacing scale definida (base 4px)
- [ ] Botão CTA primário desenhado com estados (default, hover, focus)
- [ ] Card de depoimento desenhado
- [ ] CSS variables documentadas em bloco :root{}
- [ ] Regras de aplicação por peça (landing, email, criativo)
