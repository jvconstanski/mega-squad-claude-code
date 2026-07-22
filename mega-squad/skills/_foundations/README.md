# _foundations — Referência cruzada (não é skill standalone)

Esta pasta NÃO é uma skill invocável via `/foundations`. É uma **biblioteca de referência** consumida por múltiplas skills via path absoluto.

## Conteúdo

| Arquivo | Conteúdo | Consumido por |
|---------|----------|---------------|
| `consciousness-levels.md` | 5 níveis de consciência (Schwartz) — diagnóstico obrigatório antes de qualquer copy | `/hookmaster`, `/sales-page`, `/vsl`, `/email-sequences`, `/mql-sniper`, `/perpetuo`, `/session-funnel`, `/copy-conversacional` |
| `10-mestres.md` | Essência dos 10 mestres da copy (Ogilvy, Halbert, Hopkins, Caples, Kennedy, Schwartz, Sugarman, Brunson, Georgi, Masterson) | `/hookmaster`, `/sales-page`, `/vsl`, `/final-review` (Dimensão 12) |
| `story-frameworks.md` | 6 frameworks de storytelling | `/vsl`, `/email-sequences`, `/copy-conversacional` (estrutura de bloco de história) |
| `testimonial-framework.md` | 7 tipos de depoimento + onde colocar cada um | `/sales-page`, `/email-sequences`, `/final-review` (verificação de prova social) |

## Por que existe como pasta separada

Esses 4 arquivos são **knowledge base transversal** — quase toda skill de copywriting precisa deles. Em vez de duplicar o conteúdo dentro de cada skill, eles ficam aqui e cada skill linka via path absoluto:

```
skills/copywriting/_foundations/consciousness-levels.md
skills/copywriting/_foundations/10-mestres.md
skills/copywriting/_foundations/story-frameworks.md
skills/copywriting/_foundations/testimonial-framework.md
```

## Regra de uso

- **NÃO** invocar via `/foundations` (não tem SKILL.md propositalmente)
- **Carregar** sob demanda quando a skill em uso indicar (cada SKILL.md lista quais foundations precisa)
- **Manter atualizado** — alteração aqui propaga pra todas as skills que consomem
