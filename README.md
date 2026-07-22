# MEGA-SQUAD — Squad de Marketing Digital para Claude Code

> Squad de marketing digital de alta conversão, operado 100% dentro do Claude Code.
> **1 orquestrador-chefe + 3 gerentes de time + 13 executores = 17 agentes especializados.**
> Especialidade em páginas e funis de vendas, cobrindo estratégia, copy, design, tráfego, conteúdo, comercial e produção.

Este pacote é um **export completo e autossuficiente**. Contém o squad inteiro, os arquivos de registro globais e as instruções para instalar em qualquer máquina com Claude Code.

---

## O que é o MEGA-SQUAD

O MEGA-SQUAD transforma o Claude Code em um time de marketing digital inteiro. Em vez de você conversar com um assistente genérico, você conversa com um **orquestrador** (o REGENTE) que diagnostica sua demanda, monta um plano de execução e delega cada tarefa ao especialista certo — copywriter, diretor de arte, arquiteto-web, gestor de tráfego, e assim por diante.

Cada agente tem **autoridade exclusiva** sobre seu domínio (ninguém escreve copy além do copywriter; ninguém constrói HTML além do arquiteto-web), toda entrega passa por **gates de qualidade** (revisão anti-IA de copy e de visual), e o orquestrador garante que as peças "conversem entre si" (mesma oferta, mesmo tom, mesma promessa em toda a campanha).

O squad é **genérico** — não tem cliente embutido. O contexto de cada cliente entra por projeto, através de um briefing e de um documento de tom de voz gerado pelo Pesquisador.

---

## Pré-requisitos

1. **Claude Code instalado** (CLI, desktop, VS Code ou JetBrains). Se ainda não tem: <https://claude.com/claude-code>.
2. **Uma conta com acesso ao modelo Opus** — todos os 17 agentes rodam em `model: opus`.
3. **Git Bash ou PowerShell** (no Windows) para copiar os arquivos. No macOS/Linux, o terminal padrão.

Nenhuma dependência de Python, Node ou banco de dados. O squad é 100% arquivos Markdown lidos pelo Claude Code.

---

## Como o Claude Code "instala" os agentes (o mecanismo)

Vale entender o modelo antes de rodar os passos — é o que faz o import ser à prova de erro.

O Claude Code descobre subagentes lendo arquivos `.md` em **duas pastas de agentes**:

- **Global (todos os projetos):** `~/.claude/agents/` — no Windows, `C:\Users\<você>\.claude\agents\`
- **Do projeto:** `<projeto>/.claude/agents/`

Cada arquivo `.md` nessa pasta com um bloco de frontmatter YAML (`name`, `description`, `tools`, `model`) vira um **subagent_type** que o orquestrador pode chamar via a ferramenta `Task`. O `name` do YAML é o ID técnico (ex.: `ms-verso`), e é isso que aparece em `Task(subagent_type='ms-verso')`.

O MEGA-SQUAD usa um padrão de **wrapper fino + fonte de verdade**:

```
~/.claude/agents/ms-verso.md   ← WRAPPER (registra o agente no Claude Code)
        │  contém frontmatter (name/description/tools/model)
        │  e no corpo manda: "leia o arquivo-fonte abaixo por caminho absoluto"
        ▼
<squad>/agents/copy/copywriter.md   ← FONTE DE VERDADE (a persona completa)
```

O wrapper é curto: ele só registra o agente e aponta, **por caminho absoluto**, para o `agent.md`-fonte que contém a persona real. Editar a persona = editar o arquivo-fonte, nunca o wrapper.

**Consequência prática do caminho absoluto:** os wrappers e o comando `/megasquad-on` deste pacote vêm com o caminho neutralizado como o placeholder **`<CAMINHO_DO_SQUAD>`**. Ao instalar, você troca esse placeholder pelo caminho real onde colocou a pasta `mega-squad` na sua máquina. O passo 4 abaixo faz exatamente isso — e a forma mais segura é pedir ao próprio Claude Code (passo 5).

---

## Estrutura deste pacote

```
MEGA-SQUAD-EXPORT/
├── README.md                       ← este arquivo
├── mega-squad/                     ← O SQUAD (fonte de verdade — 84 arquivos)
│   ├── CLAUDE.md                   ← manual do squad (hierarquia, roteamento, gates)
│   ├── agents/                     ← as 17 personas completas (agent.md-fonte)
│   │   ├── orquestracao/           ← maestro, gerente-copy, gerente-design, gerente-operacoes
│   │   ├── estrategia/             ← pesquisador, estrategista
│   │   ├── copy/                   ← copywriter
│   │   ├── design/                 ← diretor-arte, arquiteto-web, otimizador
│   │   └── operacoes/              ← atlas, spark, pixel, trafego, social-media, comercial, analista
│   ├── rules/                      ← as 4 regras de nível-sistema
│   │   ├── authority-matrix.md     ← quem possui o quê (autoridade exclusiva)
│   │   ├── delegation-protocol.md  ← contrato de delegação (7 campos)
│   │   ├── parallelism.md          ← quando paralelo, quando sequencial
│   │   └── quality-gates.md        ← os 5 gates de qualidade
│   ├── skills/                     ← base de conhecimento (copy, design, foundations)
│   ├── references/                 ← exemplo de entrega completa (funil low-ticket)
│   └── .claude/commands/           ← comandos de atalho por agente (versão local)
│
└── claude-global-files/            ← O QUE VAI PARA ~/.claude (registro global)
    ├── agents/                     ← os 17 wrappers finos (ms-*.md)
    └── commands/                   ← megasquad-on.md (o comando de ativação)
```

> **Visão rápida:** `mega-squad/` é o corpo do squad; `claude-global-files/` é a "ficha de registro" que o Claude Code lê no boot.

---

## Instalação passo a passo

### Passo 1 — Escolha onde vai morar o squad

Coloque a pasta `mega-squad/` em um lugar estável e permanente. Sugestão:

- **Windows:** `C:\Users\<você>\Documents\SQUADS\MEGA-SQUAD`
- **macOS/Linux:** `~/SQUADS/MEGA-SQUAD`

Copie o conteúdo de `mega-squad/` deste pacote para lá. **Anote esse caminho** — ele é referenciado pelos wrappers.

> Escolha um caminho que você **não vá mover depois**. Se mover a pasta, os wrappers quebram (apontam para caminho absoluto) e você precisa reescrevê-los.

### Passo 2 — Copie os wrappers para a pasta global de agentes

Copie os 17 arquivos de `claude-global-files/agents/ms-*.md` para:

- **Windows:** `C:\Users\<você>\.claude\agents\`
- **macOS/Linux:** `~/.claude/agents/`

Se a pasta `agents` ainda não existir, crie.

### Passo 3 — Copie o comando de ativação

Copie `claude-global-files/commands/megasquad-on.md` para:

- **Windows:** `C:\Users\<você>\.claude\commands\`
- **macOS/Linux:** `~/.claude/commands/`

Isso registra o slash command `/megasquad-on`.

### Passo 4 — Substitua o placeholder pelo seu caminho (crítico)

Os 17 wrappers e o comando `megasquad-on.md` vêm com o caminho neutralizado como o placeholder:

```
<CAMINHO_DO_SQUAD>
```

Troque **todas** as ocorrências de `<CAMINHO_DO_SQUAD>` pelo caminho absoluto que você escolheu no Passo 1 (o lugar onde a pasta `mega-squad` foi copiada). Exemplo no Windows: `C:\Users\<você>\Documents\SQUADS\MEGA-SQUAD`. Os arquivos a editar:

- Os 17 arquivos `~/.claude/agents/ms-*.md`
- `~/.claude/commands/megasquad-on.md`

Faça manualmente (buscar e substituir no seu editor) **ou** deixe o Claude Code fazer — ver o Passo 5, que é o jeito recomendado e sem erro.

### Passo 5 — (Recomendado) Deixe o Claude Code finalizar a instalação

Abra o Claude Code e cole um pedido assim, ajustando o caminho:

> Instalei o MEGA-SQUAD. A pasta-fonte do squad está em `<SEU_CAMINHO_REAL>`. Os wrappers em `~/.claude/agents/ms-*.md` e o comando `~/.claude/commands/megasquad-on.md` contêm o placeholder `<CAMINHO_DO_SQUAD>`. Substitua em todos esses arquivos o placeholder pelo meu caminho real, e confirme que os 17 wrappers foram atualizados.

O Claude Code vai localizar e reescrever os caminhos com precisão. É o método mais seguro porque ele valida arquivo por arquivo.

### Passo 6 — Reinicie o Claude Code

**Obrigatório.** O registro de agentes é carregado **no início da sessão**. Feche e reabra o Claude Code (ou inicie uma nova sessão) para que os 17 `ms-*` sejam reconhecidos.

### Passo 7 — Ative e teste

Em uma sessão nova:

```
/megasquad-on
```

O assistente principal assume o papel de **REGENTE** e se apresenta com o greeting do orquestrador. Peça algo real:

```
Quero uma página de vendas para o meu curso de finanças pessoais.
```

O REGENTE deve responder com um **plano de execução** (diagnóstico, fluxo com etapas paralelas/sequenciais, coerência cruzada) e pedir sua confirmação antes de disparar — sem escrever a copy ele mesmo.

---

## Verificação rápida (checklist)

- [ ] `mega-squad/` copiado para um caminho permanente.
- [ ] 17 arquivos `ms-*.md` em `~/.claude/agents/`.
- [ ] `megasquad-on.md` em `~/.claude/commands/`.
- [ ] Todos os caminhos absolutos reescritos para o seu caminho (Passo 4/5).
- [ ] Claude Code reiniciado.
- [ ] `/megasquad-on` responde com o greeting do REGENTE.
- [ ] Uma demanda real gera um **plano de execução**, não uma entrega direta.

---

## Os 17 agentes (mapa de instalação)

| Nome de exibição | subagent_type | tem `Task`? | Persona-fonte (dentro de `mega-squad/`) |
|------------------|---------------|:-----------:|------------------------------------------|
| **REGENTE** (orquestrador-chefe) | `ms-regente` | sim | `agents/orquestracao/maestro.md` |
| **PLUMA** (gerente de copy) | `ms-pluma` | sim | `agents/orquestracao/gerente-copy.md` |
| **PRISMA** (gerente de design) | `ms-prisma` | sim | `agents/orquestracao/gerente-design.md` |
| **MOTOR** (gerente de operações) | `ms-motor` | sim | `agents/orquestracao/gerente-operacoes.md` |
| **FARO** (pesquisador) | `ms-faro` | não | `agents/estrategia/pesquisador.md` |
| **BÚSSOLA** (estrategista) | `ms-bussola` | não | `agents/estrategia/estrategista.md` |
| **VERSO** (copywriter) | `ms-verso` | não | `agents/copy/copywriter.md` |
| **ATELIÊ** (diretor de arte) | `ms-atelie` | não | `agents/design/diretor-arte.md` |
| **CONCRETO** (arquiteto-web) | `ms-concreto` | não | `agents/design/arquiteto-web.md` |
| **LUPA** (otimizador / CRO) | `ms-lupa` | não | `agents/design/otimizador.md` |
| **CÓDEX** (estúdio · estrategista de criativos) | `ms-codex` | não | `agents/operacoes/estudio/atlas.md` |
| **PALCO** (estúdio · copy de criativos em lote) | `ms-palco` | não | `agents/operacoes/estudio/spark.md` |
| **FORJA** (estúdio · arte em lote + GHL) | `ms-forja` | não | `agents/operacoes/estudio/pixel.md` |
| **ALCANCE** (tráfego pago) | `ms-alcance` | não | `agents/operacoes/trafego.md` |
| **PULSO** (social media) | `ms-pulso` | não | `agents/operacoes/social-media.md` |
| **FECHO** (comercial) | `ms-fecho` | não | `agents/operacoes/comercial.md` |
| **ÁBACO** (analista) | `ms-abaco` | não | `agents/operacoes/analista.md` |

Os 4 orquestradores (REGENTE + os 3 gerentes) têm a ferramenta `Task` porque **delegam**. Os 13 executores não têm `Task` — eles produzem e devolvem ao orquestrador, nunca chamam outro agente diretamente.

> **Nota de nomenclatura do Estúdio:** os IDs de arquivo-fonte (`atlas.md`, `spark.md`, `pixel.md`) são herança de uma versão anterior. Os nomes de exibição e a função **real** são CÓDEX (estrategista de criativos), PALCO (copy em lote) e FORJA (arte em lote + implementação GoHighLevel). Alinhar os nomes de arquivo é uma pendência de organização do João, mas **não afeta o funcionamento** — o que vale é o `subagent_type`.

---

## Como usar no dia a dia — 3 modos

1. **Implícito (padrão):** descreva a demanda em linguagem natural. O REGENTE classifica, afina o briefing, monta o plano, roteia e entrega.
   ```
   Quero um funil de captura + página de vendas + 3 emails para o produto X.
   ```

2. **Direto a um agente:** chame o agente pelo papel para pular o orquestrador.
   ```
   @copywriter escreve 10 hooks para o anúncio do webinar.
   ```

3. **Por skill:** termos-gatilho carregam a skill certa automaticamente (ex.: mencionar "GoHighLevel/custom code" faz a FORJA carregar a skill de implementação GHL).

Para desligar o squad e voltar ao Claude Code puro, é só iniciar uma sessão nova sem `/megasquad-on`.

---

## Solução de problemas

| Sintoma | Causa provável | Correção |
|---------|----------------|----------|
| `Task` falha com **"agent not found"** | O registro de agentes carrega no boot da sessão | **Reinicie o Claude Code uma vez.** Se persistir, confira que os 17 `ms-*.md` estão em `~/.claude/agents/`. |
| O agente abre mas age genérico / "não acha a persona" | O placeholder `<CAMINHO_DO_SQUAD>` não foi substituído pelo seu caminho real | Refaça o Passo 4/5 — troque o placeholder pelo seu caminho. |
| `/megasquad-on` não existe | `megasquad-on.md` não está em `~/.claude/commands/` | Copie o arquivo (Passo 3) e reinicie. |
| O REGENTE escreve a copy ele mesmo | Ativação incompleta (não leu a persona) | Confira o caminho absoluto dentro de `megasquad-on.md` e reinicie. |
| Skill de copy/design não carrega | A skill é lida por caminho absoluto a partir do arquivo-fonte | Confirme que a pasta `skills/` veio junto em `mega-squad/` e que o caminho no wrapper está correto. |

---

## O que NÃO mexer

- **Não edite os wrappers** para mudar a persona — edite o `agent.md`-fonte correspondente (coluna da tabela acima). O wrapper é só o registro.
- **Não mova a pasta `mega-squad/`** depois de instalar sem reescrever os caminhos absolutos.
- **Não misture** este squad com outro squad que também registre agentes `ms-*` (colisão de nomes).

---

*MEGA-SQUAD — export para instalação em Claude Code. Squad genérico, sem cliente embutido: o contexto entra por projeto via briefing + documento de tom de voz.*
