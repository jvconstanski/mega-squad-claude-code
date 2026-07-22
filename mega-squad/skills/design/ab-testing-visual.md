# A/B Testing Visual — Metodologia de Testes Visuais

Framework para criar, executar e analisar testes A/B em peças visuais de funis de vendas.

---

## Princípio Fundamental

**Um teste A/B válido muda UMA variável por vez.** Se mudar headline E cor do CTA ao mesmo tempo, não é possível saber qual mudança causou o resultado. Isso não é teste — é chute.

---

## Hierarquia de Impacto (o que testar primeiro)

Testar na ordem de maior para menor impacto potencial em conversão:

### Tier 1 — Alto Impacto (testar PRIMEIRO)
1. **Headline principal** — a mensagem que o visitante lê primeiro
2. **Oferta** — o que está sendo oferecido (bundle, preço, garantia)
3. **CTA principal** — texto, cor, posição do botão de ação
4. **Hero section** — imagem vs vídeo, layout do above the fold

### Tier 2 — Médio Impacto
5. **Prova social** — tipo (depoimento vs número vs logo), posição
6. **Layout da página** — ordem das seções, 1 coluna vs 2
7. **Formato do conteúdo** — texto longo vs curto, com imagem vs sem

### Tier 3 — Baixo Impacto (testar por ÚLTIMO)
8. **Cores** — paleta geral, cor de fundo das seções
9. **Tipografia** — fonte, tamanho, peso
10. **Micro-copy** — labels, placeholders, textos auxiliares
11. **Espaçamento** — padding, margin, whitespace

---

## Framework de Teste

### Estrutura da Hipótese
```
SE mudarmos [ELEMENTO]
DE [estado atual]
PARA [estado novo]
ENTÃO [métrica] vai [direção]
PORQUE [razão baseada em dados/padrão]
```

### Exemplo
```
SE mudarmos o CTA
DE "Saiba mais" (azul, 14px)
PARA "Quero minha vaga agora" (laranja, 18px)
ENTÃO o click-through rate vai aumentar
PORQUE o texto é orientado a benefício e o botão tem maior contraste visual
```

---

## Tipos de Variação por Peça

### Landing Page
| Elemento | Variação A (controle) | Variação B (teste) | Métrica |
|----------|----------------------|--------------------|---------|
| Headline | Focada no produto | Focada no resultado | Conversion rate |
| Hero | Imagem estática | Vídeo autoplay | Time on page, CVR |
| CTA cor | Azul (marca) | Laranja (contraste) | CTR |
| CTA texto | "Comprar agora" | "Quero meu resultado" | CTR |
| Social proof | 3 depoimentos texto | 1 vídeo depoimento | CVR |
| Layout | Seção de preço no meio | Preço no final | CVR |
| Formulário | 4 campos | 2 campos (nome + email) | Form completion |
| Garantia | Texto simples | Badge visual + texto | CVR |

### Email
| Elemento | Variação A | Variação B | Métrica |
|----------|-----------|-----------|---------|
| Subject line | Direto ("Sua vaga expira hoje") | Curiosidade ("Você viu isso?") | Open rate |
| Preheader | Complementa subject | Repete benefício | Open rate |
| CTA | 1 botão no final | 2 botões (meio + final) | Click rate |
| Layout | Texto puro | HTML com imagem hero | Click rate |
| Remetente | Nome da empresa | Nome pessoal | Open rate |
| Horário | 9h manhã | 19h noite | Open rate |

### Criativos (Anúncios)
| Elemento | Variação A | Variação B | Métrica |
|----------|-----------|-----------|---------|
| Hook visual | Foto de resultado | Foto de problema | CTR |
| Formato | Estático 1:1 | Carrossel 4:5 | CTR, CPC |
| Copy overlay | Com texto na imagem | Imagem limpa | CTR |
| Ângulo | Dor (evitar perda) | Desejo (ganhar resultado) | CTR, CVR |
| CTA | "Saiba mais" | "Compre agora" | CTR, ROAS |

---

## Cálculo de Amostra Mínima

Para significância estatística (95% confiança, 80% poder, lift 20% relativo):

| Taxa base de conversão | Visitors por variação | Total (A+B) |
|------------------------|----------------------|-------------|
| 1% | 25.500 | 51.000 |
| 2% | 12.600 | 25.200 |
| 3% | 8.300 | 16.600 |
| 5% | 4.900 | 9.800 |
| 10% | 2.400 | 4.800 |
| 20% | 1.100 | 2.200 |
| 30% | 700 | 1.400 |
| 40% | 500 | 1.000 |

**Regra prática:** se tem menos de 1.000 visitors/semana, teste mudanças grandes (Tier 1). Mudanças sutis (Tier 3) precisam de volume alto para detectar diferença.

---

## Erros Comuns a Evitar

### 1. Parar o teste cedo demais
- Resultado "positivo" com 50 conversões não é confiável
- Mínimo: 100 conversões por variação OU significância estatística calculada
- Rodar pelo menos 7 dias completos (captura todos os dias da semana)

### 2. Mudar múltiplas variáveis
- "Nova headline + nova imagem + novo CTA" = impossível saber o que causou o resultado
- Exceção: teste radical (página completamente nova vs original) — válido como primeiro teste

### 3. Peek-and-stop
- Olhar os resultados diariamente e parar quando favorável = viés de confirmação
- Definir duração/amostra ANTES de começar e respeitar

### 4. Ignorar segmentos
- Resultado geral pode mascarar diferenças: mobile pode preferir A, desktop pode preferir B
- Sempre segmentar: device, fonte de tráfego, dia da semana

### 5. Testar mudanças insignificantes
- Mudar padding de 16px para 20px não vai mover a agulha
- Focar em mudanças que o visitante realmente percebe (headline, CTA, oferta)

### 6. Não documentar
- Sem documentação, o mesmo teste será repetido no futuro
- Registrar: hipótese, variações, resultado, aprendizado, próximo teste

---

## Template de Documentação de Teste

```markdown
## Teste #[N] — [Nome descritivo]

**Data:** [início] a [fim]
**Peça:** [landing page / email / criativo]
**Elemento testado:** [headline / CTA / imagem / etc]

### Hipótese
SE mudarmos [X] DE [A] PARA [B], ENTÃO [métrica] vai [direção] PORQUE [razão].

### Variações
- **Controle (A):** [descrição + screenshot/link]
- **Teste (B):** [descrição + screenshot/link]

### Resultados
| Variante | Visitors | Conversões | Taxa | Confiança |
|----------|----------|-----------|------|-----------|
| A (controle) | [n] | [n] | [%] | — |
| B (teste) | [n] | [n] | [%] | [%] |

### Resultado: [VENCEDOR A/B] / [INCONCLUSIVO]
**Lift:** [+/- X%]
**Aprendizado:** [o que aprendemos sobre o público/produto]
**Próximo teste:** [baseado neste aprendizado, testar...]
```

---

## Ferramentas Recomendadas

### Para Landing Pages
- Google Optimize (descontinuado, mas alternativas: VWO, Optimizely)
- Unbounce (split testing nativo)
- Hotjar (heatmaps + recordings para entender o "porquê")

### Para Emails
- ActiveCampaign, Mailchimp, RD Station — A/B testing nativo
- Litmus / Email on Acid — preview em múltiplos clientes

### Para Criativos
- Meta Ads Manager — A/B testing nativo com Dynamic Creative
- Criativo manual: duplicar campanha, mudar 1 variável, mesmo público

### Calculadoras
- Cálculo de amostra: fórmula z-test para duas proporções
- Regra simplificada: (16 × p × (1-p)) / (MDE²) por variação
  - p = taxa de conversão base
  - MDE = minimum detectable effect (lift relativo desejado)
