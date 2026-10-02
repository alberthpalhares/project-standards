# Referencia: Sugestao de Modelo e Effort

> Carregue este arquivo ao sugerir modelo/effort para um pedaco, uma spec ou uma auditoria.
>
> **Esta tabela envelhece.** Nomes de modelo, IDs e niveis de effort mudam a cada poucos
> meses. Antes de sugerir, confira o que o harness oferece hoje (menu de modelos, `/model`,
> documentacao). Se o modelo citado aqui nao existir mais, use a **regra geral** do fim
> deste arquivo e avise o usuario que a tabela precisa de atualizacao.
> Ultima revisao desta tabela: 10/2026. Fonte dos niveis do Codex: referencia oficial de
> configuracao (`learn.chatgpt.com/docs/config-file/config-reference`, `model_reasoning_effort`).

---

## Principio

Separe **planejar** de **executar**:

- **Planejar** (entrevista, plano, decomposicao em pedacos, spec de fase, portao de entrada,
  auditoria de fim de fase, decisao dificil de desfazer) pede o modelo de raciocinio mais
  forte. Errar aqui contamina tudo o que vem depois.
- **Executar** (escrever testes, implementar um pedaco ja especificado, refatorar seguindo um
  plano aprovado) pede um modelo forte e mais barato — a spec ja carrega o raciocinio.
- **Mecanico** (boilerplate, renomear, formatar, testes triviais) pede o mais barato.

IDs atuais (API Claude): Fable 5.1 `claude-fable-5-1` · Opus 5.5 `claude-opus-5-5` ·
Sonnet 5.5 `claude-sonnet-5-5` · Haiku 4.5 `claude-haiku-4-5-20251001`.

---

## Valores reais de effort (por harness)

| Harness | Effort disponivel |
|---------|-------------------|
| Claude Code | `low` · `medium` · `high` · `xhigh` · `max` (+ modos **Fast** `/fast` e **Ultracode** — custo de token irrestrito) |
| Codex | `low` · `medium` · `high` · `xhigh` · `max` · `ultra` — **cada modelo anuncia o subconjunto que aceita**; modelos anteriores tambem aceitavam `minimal`. Padrao: `medium` |
| Outros (Antigravity, Cursor, Gemini CLI) | Use o seletor de modelo do harness; se nao houver effort, sugira so o modelo |

**Codex — como trocar** (`model_reasoning_effort` no `~/.codex/config.toml`):
- Permanente: `model_reasoning_effort = "high"` no `config.toml` (ou num `[profiles.<nome>]`).
- So uma execucao: `codex -c model_reasoning_effort="xhigh"`.
- No meio da sessao: `/model` (escolhe modelo e effort).
- **Planejar ≠ executar no proprio Codex**: `plan_mode_reasoning_effort` define um effort so
  para o modo de planejamento (ex.: `xhigh` para planejar, `medium` para executar) — aplica o
  principio acima sem trocar de modelo.

Antes de sugerir um nivel do Codex, confira se o modelo escolhido o anuncia (`/model` mostra);
pedir um nivel que o modelo nao tem falha ou cai no padrao.

---

## Tabela por tipo de tarefa (TEM PRECEDENCIA sobre a por tier)

| Tarefa | Sugestao | Alternativa economica |
|--------|----------|-----------------------|
| Planejamento: plano, decomposicao, spec de fase, arquitetura | Claude Fable 5.1 (`claude-fable-5-1`) · high | Claude Opus 5.5 · high |
| Raciocinio critico ou irreversivel: migracao de dados, seguranca/isolamento, auditoria de fim de fase | Claude Fable 5.1 · xhigh | Claude Opus 5.5 · high |
| Spec de um pedaco / cenarios BDD | Claude Sonnet 5.5 · medium | Claude Haiku 4.5 · low |
| TDD — escrever testes | Claude Sonnet 5.5 · medium | Claude Haiku 4.5 · low |
| Implementacao comum de pedaco ja especificado | Claude Sonnet 5.5 · high | Claude Sonnet 5.5 · medium |
| Implementacao complexa / raciocinio pesado | Claude Opus 5.5 · high | Codex Sol 6.1 · medium |
| Refatoracao de monolito | Claude Opus 5.5 · high | Claude Sonnet 5.5 · high |
| Revisao de codigo | Claude Sonnet 5.5 · high | Claude Opus 5.5 · medium (se tocar seguranca) |
| Boilerplate / setup / testes triviais | Claude Haiku 4.5 · low | — |

## Tabela por tier (use SO se a tarefa nao estiver na tabela acima)

| Tier | Execucao (qualidade) | Execucao (economia) | Planejamento |
|------|----------------------|---------------------|--------------|
| T0 | Claude Sonnet 5.5 · medium | Claude Haiku 4.5 · low | — |
| T1 | Claude Sonnet 5.5 · medium | Claude Haiku 4.5 · low | — |
| T2 | Claude Sonnet 5.5 · high | Claude Sonnet 5.5 · medium | Claude Opus 5.5 · medium |
| T3 | Claude Opus 5.5 · medium | Claude Sonnet 5.5 · high | Claude Fable 5.1 · high |
| T4 | Claude Opus 5.5 · high | Claude Opus 5.5 · medium / Codex Sol 6.1 · medium | Claude Fable 5.1 · high |

---

## Regra geral (vale quando a tabela estiver velha)

Quanto mais **complexo, arriscado ou irreversivel**, mais forte o modelo e maior o effort.
Quanto mais **mecanico ou repetitivo**, mais barato e rapido. Reserve `xhigh`/`max`/Ultracode
para raciocinio critico ou irrecuperavel (no Codex, `xhigh`/`max`/`ultra`, conforme o modelo).
Sempre ofereca a alternativa economica junto.

---

## Como informar

1. **No chat**, antes de iniciar cada pedaco, em formato fixo:

   > Sugestao de modelo para esta tarefa: **Opus 5.5 · high** (alternativa economica:
   > **Sonnet 5.5 · medium**). Troque o modelo/effort se quiser otimizar custo/qualidade.

2. **Onde registrar a sugestao**:
   - Fluxo A (novo) → topo do plano de implementacao e em cada pedaco.
   - Fluxos B e C → topo da spec do pedaco ou em `STATUS.md`.

3. **Onde registrar o que foi USADO**: uma linha no historico do `STATUS.md` (ou na secao de
   correcoes da spec): `pedaco X — Opus 5.5 · high`. E o minimo de PDD; o arquivo em
   `/prompts/` so existe se o projeto quiser (ver SKILL.md, secao PDD).

Se o harness nao expoe troca de modelo/effort, pule a sugestao.
