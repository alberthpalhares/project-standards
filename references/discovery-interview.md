# Referencia: Entrevista de Descoberta e Calculo do Tier

> Carregue este arquivo **antes** de fazer a entrevista (Passo Zero da SKILL.md).
> So entreviste se o tier **nao** estiver declarado no projeto (Passo Menos-Um).

---

## Antes de perguntar: o tier ja esta declarado?

Procure, nesta ordem, por "Tier", "T0".."T4" ou "project-standards":

1. `AGENTS.md` (fonte unica de regras, quando existir)
2. `CLAUDE.md`, `GEMINI.md`, `.cursorrules` (normalmente so apontam para o `AGENTS.md`)
3. `STATUS.md` (campo `Tier` da Visao Geral)
4. `README.md` (projetos T0/T1 sem arquivo de regras)

| Resultado da busca | Acao |
|--------------------|------|
| Achou um tier, sem conflito | Anuncie em 1 linha e siga: "Tier T3 declarado em AGENTS.md — sigo com ele (diga se quiser reclassificar)." |
| Achou tiers diferentes em arquivos diferentes | Pergunte qual vale. Corrija o arquivo errado no mesmo commit |
| Nao achou | Faca a entrevista abaixo |
| Usuario pediu para pular a entrevista | Assuma **T1** e grave isso como provisorio |

---

## Como conduzir

Faca as 5 perguntas em **uma unica chamada** de `AskUserQuestion` (ou a tool equivalente do
harness). Se nao houver tool, liste as 5 perguntas numeradas no chat e aguarde as respostas.
Adapte a linguagem ao tom do usuario. Se o dono do projeto nao e programador, troque jargao
por exemplo concreto.

**NAO assuma respostas. Pergunte.**

### Pergunta 1 — O que voce vai construir?

| Resposta | Sinal |
|----------|-------|
| Um script, automacao ou ferramenta de linha de comando | T1 |
| Uma pagina, site simples ou API pequena | T2 |
| Um app/sistema com login, CRUD e algumas telas | T3 |
| Um sistema grande com muitos modulos (ERP, marketplace, SaaS) | T4 |
| Um relatorio, analise de dados ou documento tecnico | T0 (sem metodologia de codigo) |
| Um pipeline de dados ou ETL | T1 ou T2 |
| Nao sei ainda, quero explorar | T1 (prototipo, sobe depois se precisar) |

### Pergunta 2 — Qual a expectativa de vida deste projeto?

| Resposta | Ajuste |
|----------|--------|
| Descartavel / prova de conceito / aprendizado | Reduzir 1 tier |
| Vai durar semanas/meses | Manter |
| Vai durar anos e crescer | Aumentar 1 tier |

### Pergunta 3 — Quantas areas diferentes o projeto tem?

> "Areas" = modulos, dominios, contextos que fazem coisas distintas.
> Ex.: "Usuarios + Pagamentos + Estoque" = 3 areas.

| Resposta | Sinal |
|----------|-------|
| So uma coisa (1 responsabilidade) | T1 |
| 2-3 areas relacionadas | T2 ou T3 |
| 4+ areas distintas | T3 ou T4 |

### Pergunta 4 — Tem regras de negocio?

> Regras de negocio = calculos, validacoes, permissoes, workflows, condicoes.
> "Se o cliente e VIP, desconto de 10%" e uma regra de negocio.

| Resposta | Sinal |
|----------|-------|
| Nao, e bem direto | T1 |
| Poucas e simples | T2 |
| Sim, varias | T3 |
| Complexas, com excecoes e dependencias | T4 |

### Pergunta 5 — Quem vai manter este codigo depois?

| Resposta | Ajuste |
|----------|--------|
| Ninguem (uso unico) | Reduzir 1 tier |
| So eu | Manter |
| Eu e IAs em sessoes futuras | Aumentar 1 tier |
| Equipe / multiplas pessoas | Aumentar 1 tier |

---

## Calculando o Tier Final (deterministico)

1. **Sinais numericos** (P1, P3, P4): T0=0, T1=1, T2=2, T3=3, T4=4. Intervalo ("T2 ou T3") → use o MENOR.
2. **Base** = mediana dos 3 sinais.
3. **Ajustes** (P2 e P5): Aumentar = +1, Manter = 0, Reduzir = -1. Some os dois.
4. **Resultado** = clamp(base + ajustes, 0, 4).
5. **T0 imune**: se P1 = T0, resultado = T0 (ignore ajustes; se virar codigo, reavalie pela Secao D).
6. **Desempate**: na duvida entre dois tiers, escolha o MENOR. Subir depois e facil.

| P1 | P2 | P3 | P4 | P5 | Conta | Resultado |
|----|----|----|----|----|-------|-----------|
| T2 | Aumentar | T2 | T4 | Manter | mediana(2,2,4)=2 → 2+1+0=3 | **T3** |
| T1 | Manter | T1 | T2 | Manter | mediana(1,1,2)=1 → 1+0+0=1 | **T1** |
| T4 | Aumentar | T4 | T4 | Aumentar | mediana(4,4,4)=4 → 4+1+1=6 → clamp | **T4** |

---

## Apresentando o resultado

```
Resultado da Entrevista:
- Tipo: [P1] · Vida util: [P2] · Areas: [P3] · Regras: [P4] · Manutencao: [P5]

→ Tier classificado: T[X] — [nome do tier]
→ Metodologias que vou aplicar: [lista]
→ O que vou PULAR: [lista]
→ Onde vou gravar o tier: [AGENTS.md | STATUS.md | README.md]

Concorda ou quer ajustar?
```

**Aguarde confirmacao antes de prosseguir.**

---

## Depois de confirmar: gravar o tier

Grave o tier no arquivo de regras para que nenhuma sessao futura, em nenhuma IDE, repita a
entrevista:

| Situacao | Onde gravar |
|----------|-------------|
| Projeto tem (ou vai ter) `AGENTS.md` | Uma linha na secao "O que e este projeto": `Classificacao project-standards: **T3** (DDD + SDD + BDD + TDD).` |
| T1 sem arquivo de regras | Campo `Tier` do `STATUS.md` |
| T0 ou script de uso unico | Cabecalho do `README.md` ou do proprio documento |

Reclassificacao (o projeto cresceu, virou codigo, encolheu) segue o mesmo caminho: muda a
linha, registra o motivo em uma linha do `CHANGELOG.md` e aplica a matriz do tier novo.
