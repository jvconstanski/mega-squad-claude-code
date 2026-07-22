# Email HTML Patterns

Knowledge base para design de emails HTML responsivos. Padrões de compatibilidade, quirks de clientes de email e templates de referência.

---

## Regras Fundamentais

### Estrutura
- **Largura máxima:** 600px (padrão da indústria — funciona em todos os clientes)
- **Layout:** table-based SEMPRE (nunca div para estrutura)
- **CSS:** inline nos elementos (Gmail app strip o `<style>` do `<head>`)
- **Encoding:** UTF-8 com declaração no `<meta>`
- **DOCTYPE:** XHTML 1.0 Transitional (melhor compatibilidade)

### O que NUNCA usar
- `display: flex` ou `display: grid` — não suportado
- `position: absolute/relative` — não funciona
- `float` para layout — unreliable entre clientes
- `margin` para spacing (usar `padding` em `<td>`)
- `background-image` sem fallback VML (Outlook não renderiza)
- `max-width` sem width fixo (Outlook ignora max-width)
- CSS shorthand (`background` vs `background-color`) — parcial
- `rem`/`em` para sizing — usar `px`
- Web fonts (não carregam na maioria dos clientes — usar web-safe stack)

### O que SEMPRE incluir
- `border="0" cellpadding="0" cellspacing="0"` em todas as tables
- `width` explícito em `<table>` e `<td>` (Outlook precisa)
- `alt` text em todas as `<img>` (muitos clientes bloqueiam por default)
- `width` e `height` em `<img>` (previne layout shift)
- `style="display: block;"` em `<img>` (remove gap fantasma)
- `line-height` explícito em text cells

---

## Compatibilidade por Cliente

### Gmail (Web + App)
- **Web:** suporta `<style>` no `<head>` (incluindo media queries)
- **App (Android/iOS):** STRIP todo `<style>` — só inline CSS funciona
- **Estratégia:** CSS inline como base + `<style>` no head como progressive enhancement
- **Quirk:** Gmail clipa emails > 102KB — manter abaixo disso
- **Dark mode:** Gmail inverte cores automaticamente — testar

### Outlook (365 + Desktop)
- **Engine:** Microsoft Word (sim, Word renderiza o email)
- **Não suporta:** border-radius, background-image (sem VML), max-width, padding em `<a>`
- **Suporta:** table layout, inline CSS básico, conditional comments
- **VML:** obrigatório para botões com border-radius e background-image
- **Conditional:** `<!--[if mso]>` para código Outlook-only, `<!--[if !mso]><!-->` para não-Outlook

### Apple Mail
- **Motor:** WebKit — o mais compatível
- **Suporta:** quase tudo (CSS3, media queries, web fonts)
- **Dark mode:** `prefers-color-scheme: dark` funciona
- **Nota:** não otimizar só para Apple Mail — representa ~15-20% do mercado

### Yahoo Mail
- **Quirks:** ignora media queries parcialmente, aplica estilos próprios
- **Estratégia:** não depender de media queries para funcionalidade crítica
- **Prefixo:** `@media screen and (max-width: 600px)` funciona melhor

---

## Templates de Estrutura

### Esqueleto Base
```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="color-scheme" content="light dark">
  <meta name="supported-color-schemes" content="light dark">
  <title>Título do Email</title>
  <!--[if mso]>
  <noscript>
    <xml>
      <o:OfficeDocumentSettings>
        <o:PixelsPerInch>96</o:PixelsPerInch>
      </o:OfficeDocumentSettings>
    </xml>
  </noscript>
  <![endif]-->
  <style>
    /* Progressive enhancement — stripped by Gmail app */
    @media screen and (max-width: 600px) {
      .container { width: 100% !important; }
      .stack { display: block !important; width: 100% !important; }
      .hide-mobile { display: none !important; }
    }
  </style>
</head>
<body style="margin: 0; padding: 0; background-color: #f4f4f4; -webkit-font-smoothing: antialiased;">
  <!-- Preheader (hidden preview text) -->
  <div style="display: none; max-height: 0; overflow: hidden;">
    Preheader text here (35-90 chars)&#847;&#847;&#847;...
  </div>

  <!-- Container -->
  <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color: #f4f4f4;">
    <tr>
      <td align="center" style="padding: 20px 10px;">
        <!-- Email body -->
        <table role="presentation" class="container" width="600" cellpadding="0" cellspacing="0" border="0" style="background-color: #ffffff; border-radius: 8px;">
          <!-- Content rows here -->
        </table>
      </td>
    </tr>
  </table>
</body>
</html>
```

### Botão Bulletproof (funciona em Outlook)
```html
<!-- Botão que funciona em TODOS os clientes incluindo Outlook -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" style="margin: 0 auto;">
  <tr>
    <td align="center" style="border-radius: 6px; background-color: #E63946;">
      <!--[if mso]>
      <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word" href="https://link.com" style="height:48px;v-text-anchor:middle;width:250px;" arcsize="13%" strokecolor="#E63946" fillcolor="#E63946">
        <w:anchorlock/>
        <center style="color:#ffffff;font-family:Arial,sans-serif;font-size:16px;font-weight:bold;">TEXTO DO CTA</center>
      </v:roundrect>
      <![endif]-->
      <!--[if !mso]><!-->
      <a href="https://link.com" target="_blank" style="display: inline-block; padding: 14px 32px; background-color: #E63946; color: #ffffff; font-family: Arial, sans-serif; font-size: 16px; font-weight: bold; text-decoration: none; border-radius: 6px; line-height: 1.2;">TEXTO DO CTA</a>
      <!--<![endif]-->
    </td>
  </tr>
</table>
```

### Duas Colunas (stack em mobile)
```html
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td class="stack" width="50%" valign="top" style="padding: 10px;">
      <!-- Coluna 1 -->
    </td>
    <td class="stack" width="50%" valign="top" style="padding: 10px;">
      <!-- Coluna 2 -->
    </td>
  </tr>
</table>
```

---

## Tipografia para Email

### Font stacks web-safe
- **Sans-serif:** Arial, Helvetica, sans-serif (mais seguro)
- **Sans-serif moderno:** -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif
- **Serif:** Georgia, 'Times New Roman', serif
- **Mono:** 'Courier New', Courier, monospace

### Tamanhos recomendados
- **Headline:** 28-32px, bold, line-height 1.2
- **Subheadline:** 20-24px, semibold, line-height 1.3
- **Body:** 16-18px, regular, line-height 1.5-1.6
- **Small/caption:** 13-14px, regular, line-height 1.4
- **CTA button:** 16-18px, bold, line-height 1.2

---

## Dark Mode em Email

### Estratégia de suporte
1. `<meta name="color-scheme" content="light dark">` no head
2. `<meta name="supported-color-schemes" content="light dark">`
3. Media query: `@media (prefers-color-scheme: dark) { }`
4. Outlook dark mode: seletores `[data-ogsc]` e `[data-ogsb]`

### Cuidados
- Logos com fundo transparente: adicionar padding branco ou versão dark do logo
- Imagens com fundo branco: ficam com "caixa branca" — usar fundo transparente
- Texto preto sobre fundo que será invertido: pode ficar ilegível
- Botões com border: a cor do border pode ser invertida

---

## Performance e Deliverability

### Peso do email
- **Máximo recomendado:** 80KB (Gmail clipa em 102KB)
- **Imagens:** hospedar externamente (não inline/base64 — aumenta spam score)
- **CSS:** minificar inline (remover espaços desnecessários)
- **HTML:** limpo, sem tags vazias ou redundantes

### Spam score
- Proporção texto/imagem: mínimo 60% texto, 40% imagem
- Não usar apenas uma imagem grande como email
- Incluir plain-text version
- Evitar: CAPS LOCK, "GRÁTIS", "CLIQUE AQUI", múltiplas exclamações
- Incluir: unsubscribe link, endereço físico, from name reconhecível

---

## Métricas de Referência (Mercado BR)

| Tipo de Email | Open Rate | Click Rate | CTOR |
|--------------|-----------|------------|------|
| Boas-vindas | 40-60% | 8-15% | 20-30% |
| Nurturing | 20-35% | 2-5% | 8-15% |
| Broadcast promo | 15-25% | 1-3% | 5-12% |
| Carrinho abandonado | 35-50% | 5-10% | 15-25% |
| Transacional | 60-80% | 10-20% | 15-25% |
| Último aviso | 25-40% | 3-8% | 10-20% |
