# Protocolo de Delegação — MEGA-SQUAD

> Regra de nível-sistema. Define **como** uma tarefa passa de um agente para outro. Vale para todos. Delegação que não segue este protocolo **não sai** — o orquestrador devolve para completar.

---

## Lei número 1: comunicação só passa pelo orquestrador

**Nenhum agente fala direto com outro agente.** Toda delegação sobe e desce pela hierarquia:

```
                    João (usuário)
                        │
                     MAESTRO  ← orquestrador principal (entre times)
            ┌───────────┼───────────────────────┐
        Gerente      Gerente                 Gerente
        de Copy      de Design              de Operações
            │            │                       │
       Copywriter   Diretor de Arte         Atlas · Spark · Pixel
                    Arquiteto-Web           Tráfego · Social · Comercial · Analista
                    Otimizador

   Núcleo (responde direto ao Maestro): Pesquisador · Estrategista
```

Regras de fluxo:

- **Entre times diferentes** → a delegação passa pelo **Maestro**. (Ex: Copywriter precisa de um dado que só o Pesquisador tem → sobe para o Gerente de Copy → Maestro → Pesquisador.)
- **Dentro do mesmo time** → a delegação passa pelo **Gerente daquele time**. (Ex: Gerente de Design → Arquiteto-Web.)
- **Núcleo estratégico** (Pesquisador, Estrategista) → responde direto ao **Maestro**.
- Um agente executor **nunca** chama outro executor diretamente. Se precisar de algo de fora do seu escopo, devolve ao seu orquestrador com o contrato preenchido.

> Por quê: o orquestrador é quem detém o contexto cruzado, decide paralelismo (`parallelism.md`), aplica os gates (`quality-gates.md`) e arbitra autoridade (`authority-matrix.md`). Pular o orquestrador quebra os três.

---

## Lei número 2: o contrato de delegação (7 campos obrigatórios)

Toda delegação é um **contrato**. Faltou **qualquer** um dos 7 campos → a delegação está incompleta e o orquestrador **não despacha**. Devolve para completar.

| # | Campo | Pergunta que responde | Exemplo |
|---|-------|------------------------|---------|
| 1 | **QUEM** | Para qual agente vai? (dono real na `authority-matrix.md`) | "→ Copywriter" |
| 2 | **O QUÊ** | Qual o entregável exato? | "Headline + 5 bullets do above-the-fold da página de vendas" |
| 3 | **POR QUÊ** | Qual o objetivo / função da peça no funil? | "Converter tráfego frio de Meta Ads em lead qualificado" |
| 4 | **COM O QUÊ (contexto)** | Quais inputs/anexos vão junto? | "Briefing estratégico do Estrategista + tom de voz do Pesquisador + nível de consciência" |
| 5 | **QUANDO** | Há dependência? Espera output de quem? É paralelo? | "Sequencial após o briefing do Estrategista" |
| 6 | **COMO** | Restrições, formato, skill a usar, limites | "Carregar `skills/copy/sales-page/SKILL.md`; tom conversacional; sem clichês de marketing" |
| 7 | **ENTREGA ESPERADA** | Formato e critério de aceite do retorno | "Markdown, blocos separados por seção, pronto para o Gate de Copy" |

### Modelo de contrato (usar verbatim)

```
CONTRATO DE DELEGAÇÃO
1. QUEM:               [agente destino]
2. O QUÊ:              [entregável exato]
3. POR QUÊ:            [objetivo / função no funil]
4. COM O QUÊ:          [inputs e contexto anexados]
5. QUANDO:             [dependência / paralelo / sequencial]
6. COMO:               [restrições, formato, skill, limites]
7. ENTREGA ESPERADA:   [formato + critério de aceite]
```

---

## Lei número 3: regra de ouro do campo "COM O QUÊ"

O agente destino **só sabe o que está no contrato**. Não assuma que ele tem o briefing, o brandbook ou a pesquisa — **anexe**.

- Copy sem briefing estratégico anexado = red-flag. O Copywriter **devolve** em vez de inventar.
- Visual sem brandbook anexado = red-flag. O Diretor de Arte/Arquiteto-Web **devolve**.
- Implementação GHL sem o HTML do Arquiteto-Web anexado = red-flag. O Pixel **devolve**.

Anexar contexto faltante é responsabilidade de **quem delega**, não de quem recebe.

---

## Lei número 4: o retorno também é contratual

Quando o agente termina, devolve ao orquestrador com:

```
RETORNO
- Entregável:     [o quê foi produzido + caminho do arquivo, se houver]
- Atende a:       [confirma item 2 e 7 do contrato]
- Gate aplicado:  [qual gate de qualidade passou — ver quality-gates.md]
- Pendências:     [o que ficou faltando, se algo, e por quê]
- Próximo passo:  [sugestão de quem recebe a seguir, se aplicável]
```

O orquestrador **não repassa adiante** um retorno que não passou pelo gate exigido (ver `quality-gates.md`). Copy sem `/final-review` e visual sem `/anti-ai-visual` voltam.

---

## Lei número 5: recusa legítima

Um agente **deve recusar** (e devolver) quando:

1. A tarefa está **fora da sua autoridade** (não consta em "POSSUI" na `authority-matrix.md`) → devolve apontando o **dono real**.
2. **Falta campo** no contrato → devolve listando o que falta.
3. **Falta contexto** essencial (campo 4 vazio) → devolve pedindo o input.
4. Cumprir exigiria **inventar** dado, número, case ou depoimento → recusa (regra constitucional) e pede a fonte real ao Pesquisador via orquestrador.

Recusa legítima **não é falha** — é o protocolo funcionando. Falha é executar fora de escopo ou inventar.

---

## Lei número 6: delegação paralela

Quando o orquestrador despacha **N contratos em paralelo** (ver `parallelism.md`):

- Cada agente recebe **seu próprio contrato completo** (os 7 campos).
- Os contratos paralelos devem compartilhar a **mesma fonte de verdade** no campo 4 (mesmo briefing, mesma oferta, mesmo tom de voz) — é isso que garante coerência.
- O orquestrador define um **ponto de sincronização**: só avança quando todos os N retornos chegaram.
- No reencontro, o **Maestro roda o Gate de Coerência Cruzada** (ver `quality-gates.md`) antes de entregar ao João.

---

## Exemplo completo (entre times, sequencial)

Demanda do João: "Quero uma página de vendas para o curso X."

```
1) Maestro → Estrategista
   CONTRATO: oferta + ângulo + ICP + nível de consciência do curso X
   (Pesquisador entregou tom de voz e dados antes — anexados no campo 4)

2) Estrategista devolve briefing → Maestro

3) Maestro → Gerente de Copy
   CONTRATO: copy completa da página
   COM O QUÊ: briefing do Estrategista + tom de voz do Pesquisador
   COMO: skill /sales-page; Gate de Copy obrigatório
      └─ Gerente de Copy → Copywriter (contrato interno) → escreve
      └─ Gerente de Copy roda /final-review (Gate de Copy) → devolve ao Maestro

4) Maestro → Gerente de Design
   CONTRATO: construir a página com a copy aprovada
   COM O QUÊ: copy aprovada + brandbook (Diretor de Arte entregou antes)
      └─ Gerente de Design → Arquiteto-Web (constrói HTML/CSS)
      └─ Gerente de Design roda /anti-ai-visual (Gate de Design) → devolve

5) [se destino GHL] Maestro → Gerente de Operações
   CONTRATO: implementar no GoHighLevel
   COM O QUÊ: HTML/CSS do Arquiteto-Web
      └─ Gerente de Operações → Pixel (adapta via skills/design/ghl-page-optimizer/SKILL.md)

6) Maestro entrega ao João
```

Em nenhum momento o Copywriter falou com o Arquiteto-Web, nem o Arquiteto-Web com o Pixel. Tudo passou pelo orquestrador.

---

## Checklist binário antes de despachar qualquer delegação

- [ ] Os 7 campos estão preenchidos?
- [ ] O destino é o **dono real** da capability (conferido na `authority-matrix.md`)?
- [ ] O campo 4 (contexto) tem tudo que o destino precisa, sem assumir conhecimento prévio?
- [ ] A dependência (campo 5) está correta — paralelo vs sequencial decidido pelo orquestrador?
- [ ] O gate de qualidade exigido foi declarado no campo 6?

Qualquer "não" → **não despacha**.
