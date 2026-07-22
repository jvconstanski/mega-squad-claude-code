# Conversion Design Patterns

Knowledge base para agentes de design focados em conversão. Padrões validados por dados de CRO aplicados a funis de vendas no mercado digital brasileiro.

---

## Padrões de Leitura Visual

### F-Pattern
- **Onde usar:** páginas com texto longo (página de vendas, artigos, emails)
- **Como funciona:** olho varre horizontalmente no topo, depois desce pelo lado esquerdo fazendo varreduras menores
- **Aplicação:** colocar headline no topo (barra horizontal do F), benefícios e CTAs alinhados à esquerda (barra vertical do F)
- **Erro comum:** colocar CTA no canto inferior direito — área morta no F-pattern

### Z-Pattern
- **Onde usar:** páginas com pouco texto, above the fold, landing pages de captura
- **Como funciona:** olho vai de top-left → top-right → diagonal → bottom-left → bottom-right
- **Aplicação:** logo top-left, nav top-right, headline center-left, CTA bottom-right (terminal area)
- **Erro comum:** colocar informação importante no center — não está no caminho do Z

### Gutenberg Diagram
- **Onde usar:** layouts simétricos e equilibrados
- **4 áreas:** Primary Optical (top-left), Strong Fallow (top-right), Weak Fallow (bottom-left), Terminal Area (bottom-right)
- **Aplicação:** CTA na Terminal Area — é onde o olho termina naturalmente

---

## Leis de UX para Conversão

### Fitts' Law
- Quanto maior e mais próximo o alvo, mais fácil de clicar
- **Aplicação:** botões CTA grandes (min 44x44px mobile, 48x48px recomendado), padding generoso, posição acessível com polegar em mobile

### Hick's Law
- Mais opções = mais tempo para decidir = menos conversão
- **Aplicação:** um CTA por seção, máximo 2 opções de plano, formulário com mínimo de campos

### Von Restorff Effect (Isolation Effect)
- Elemento visualmente diferente é mais lembrado e clicado
- **Aplicação:** CTA em cor contrastante ao resto da página, badge "mais popular" no plano recomendado

### Serial Position Effect
- Primeiro e último item de uma lista são mais lembrados
- **Aplicação:** benefício mais forte primeiro, CTA final com urgência

### Zeigarnik Effect
- Tarefas incompletas são mais lembradas que completas
- **Aplicação:** progress bars em checkout, "falta apenas 1 passo", quiz de qualificação com progresso visual

---

## Hierarquia Visual para Conversão

### Ordem de prioridade (above the fold)
1. **Headline** — o que é + pra quem (tamanho 2-3x do body text)
2. **Subheadline** — benefício principal ou transformação (1 linha)
3. **CTA primário** — ação desejada (cor contrastante, texto de benefício)
4. **Prova social inline** — "12.000+ alunos" ou rating stars
5. **Imagem/vídeo hero** — resultado desejado (não o produto em si)

### Ordem de prioridade (página completa)
1. Above the fold (headline + CTA + prova social)
2. Benefícios com ícones (3-5 itens, scan-friendly)
3. Vídeo de vendas ou demonstração
4. Prova social expandida (depoimentos com foto)
5. Stack da oferta (o que inclui + bônus + preço)
6. Garantia (redução de risco)
7. FAQ (tratamento de objeções)
8. CTA final com urgência

---

## CTA Design Rules

### Texto do botão
- NUNCA: "Enviar", "Clique aqui", "Submit", "Saiba mais"
- SEMPRE: orientado a benefício ou ação clara
- BONS: "Quero minha vaga", "Começar agora", "Acessar o método", "Garantir meu desconto"
- MICRO-COPY: texto abaixo do botão — "Sem compromisso", "Cancele quando quiser", "Garantia de 7 dias"

### Visual do botão
- Contraste mínimo 3:1 contra o fundo (4.5:1 para texto dentro do botão)
- Tamanho: min 44px altura mobile, padding horizontal 2x o vertical
- Arredondamento: 4-8px (muito redondo = menos sério; quadrado = muito rígido)
- Sombra sutil (2-4px, 10-20% opacidade) — dá affordance de clicável
- Hover: escurecer 10% ou elevar sombra (feedback visual)
- Estado de foco: outline visível para navegação por teclado

### Posicionamento
- SEMPRE acima da dobra (primeiro CTA)
- Repetir a cada 2-3 seções de scroll
- CTA final após FAQ/objeções
- Em mobile: botão sticky no bottom é agressivo mas eficaz para vendas

---

## Prova Social Design

### Elementos de alta conversão
- **Depoimentos:** foto real + nome + cargo/profissão + texto curto (2-3 linhas) + resultado específico
- **Números:** "12.847 alunos", "R$ 47M em vendas dos alunos", "4.8/5 estrelas"
- **Logos:** "como visto em" + logos de mídia ou clientes conhecidos
- **Screenshots:** prints de WhatsApp, Instagram comments (com consentimento)
- **Vídeo-depoimento:** thumbnail com play button > texto

### Posicionamento
- Próximo ao CTA (reforça decisão no momento de ação)
- Após a apresentação de benefícios (valida as promessas)
- No above the fold (versão compacta: "12.000+ alunos" ou star rating)

---

## Redução de Fricção

### Formulários
- Mínimo de campos possível (nome + email para opt-in; máximo)
- Labels acima do campo (nunca placeholder-only — desaparece ao digitar)
- Validação inline em tempo real (não após submit)
- Botão de submit com texto de ação (não "Enviar")
- Indicar campos obrigatórios de forma clara

### Checkout
- Progress indicator (3 passos: dados → pagamento → confirmação)
- Resumo do pedido sempre visível
- Badges de segurança (SSL, plataforma de pagamento)
- Garantia visível próxima ao botão de compra
- Opções de pagamento com ícones reconhecíveis (Pix, cartão, boleto)

### Página de vendas
- Sem menu de navegação (remove distrações)
- Sem links externos (tudo direciona ao CTA)
- Sem sidebar (foco total no conteúdo de venda)
- Exit popup (última chance) — controverso mas funciona

---

## Contraste e Acessibilidade

### WCAG AA Minimums
- Texto normal (< 18px): contraste 4.5:1
- Texto grande (>= 18px bold ou >= 24px): contraste 3:1
- Elementos interativos (botões, links): contraste 3:1
- **Ferramenta mental:** texto escuro em fundo claro quase sempre passa; texto claro em fundo colorido quase nunca passa

### Dark mode considerations
- Não inverter simplesmente as cores — ajustar saturação e brilho
- Texto branco puro (#FFFFFF) em fundo preto puro (#000000) = muito contraste, cansa a vista
- Recomendado: #E0E0E0 em #121212 (material dark)

---

## Responsividade para Conversão

### Breakpoints prioritários
- 375px (iPhone SE — menor comum)
- 390px (iPhone 14 — mais comum)
- 768px (iPad)
- 1024px (laptop)
- 1440px (desktop)

### Mobile-first rules
- Botões ocupam 100% da largura em mobile (fácil de clicar)
- Font-size mínimo 16px (evita zoom automático em iOS)
- Imagens max-width: 100% (nunca overflow)
- Padding lateral mínimo 16px (conteúdo não encosta na borda)
- Stack de colunas vertical em mobile (nunca 2 colunas abaixo de 768px em texto)
