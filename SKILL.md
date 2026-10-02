---
name: project-standards
description: >
  Use this skill when starting a NEW project, onboarding an EXISTING codebase, doing a broad
  restructuring (multiple files/modules), defining architecture, or auditing a project's
  structure and governance. Trigger words: "boas praticas", "organizar projeto", "estruturar projeto",
  "padrao de projeto", "reestruturar", "projeto novo", "iniciar projeto", "scaffold",
  "arquitetura limpa", "clean architecture", "project setup", "auditoria de projeto",
  "auditar estrutura", "fim de fase", "fechar fase", "portao de fase", "abrir fase".
  Do NOT trigger for a single-file/function refactor ("refatorar esta funcao", "renomear este arquivo").
  If the tier is already declared in AGENTS.md/CLAUDE.md/GEMINI.md/STATUS.md, confirm it and skip
  the interview. If the user asks to skip the interview, default to tier T1. Enforces
  DDD + SDD + BDD + TDD (+ optional PDD) with every rule backed by an automated check, for
  well-structured, auditable, token-efficient codebases across any stack and any AI IDE.
---

# Project Standards — Arquitetura Limpa & Boas Praticas

> Skill agnostica (qualquer stack, qualquer IDE de IA) para que um projeto siga padroes
> profissionais de organizacao, modularidade e testabilidade — com cerimonia proporcional
> ao tamanho do projeto e **regras cobradas por maquina**, nao por memoria.

## Por que esta skill existe

Projeto que cresce sem padrao vira arquivo gigante, logica duplicada e manutencao que quebra
tudo. Para a IA, isso e **desperdicio de tokens** lendo contexto inutil e codigo que colide com
partes desconhecidas. A skill integra:

| Metodologia | Papel |
|-------------|-------|
| **DDD** | Organiza por dominio de negocio, cria vocabulario comum |
| **SDD** | Especifica ANTES de codar — contrato claro |
| **BDD** | Descreve comportamento em exemplos (DADO/QUANDO/ENTAO) |
| **TDD** | Garante que cada peca funciona (RED → GREEN → REFACTOR) |
| **PDD** | Registra com que modelo/prompt cada pedaco foi gerado (opcional) |

Principio que atravessa tudo: **regra sem trava e intencao, nao regra.**

## Mapa das referencias (carregue so no ponto indicado)

| Arquivo | Leia antes de... |
|---------|------------------|
| `references/discovery-interview.md` | fazer a entrevista de descoberta (Passo Zero) |
| `references/workflows.md` | executar a Secao A, B, C ou D (passo a passo + pastas por stack) |
| `references/agents-md-template.md` | criar/reorganizar o arquivo de regras ou gravar o tier |
| `references/templates-and-examples.md` | escrever spec, BDD, GLOSSARIO, STATUS, DEBITO, IDEIAS, APRENDIZADOS, CHANGELOG; decompor monolito |
| `references/governance.md` | montar travas e a porta de verificacao; portao de entrada e auditoria de fim de fase; sistema multi-inquilino |
| `references/model-routing.md` | sugerir modelo e effort para uma tarefa |

---

## Passo Menos-Um: o tier ja esta declarado?

Antes de entrevistar, procure o tier em `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`,
`STATUS.md` e `README.md` (busca por "Tier", "T0".."T4", "project-standards").

> **As regras do projeto vencem as da skill.** Se o `AGENTS.md` do projeto diverge desta skill
> (ex.: pausa humana so em spec e BDD, limite de linha diferente), siga o projeto e, se a
> divergencia parecer acidental, aponte-a ao usuario — nao "corrija" o projeto sozinho.

- **Achou, sem conflito** → anuncie em 1 linha e siga:
  "Tier T3 declarado em AGENTS.md — sigo com ele (diga se quiser reclassificar)."
- **Achou tiers diferentes** → pergunte qual vale; corrija o arquivo errado.
- **Nao achou** → Passo Zero.

## Passo Zero: Entrevista de Descoberta (so quando o tier nao esta declarado)

**Leia `references/discovery-interview.md` antes de perguntar.** Resumo:

1. Cinco perguntas numa unica chamada (`AskUserQuestion` ou equivalente; sem tool, lista
   numerada no chat): **P1** o que vai construir · **P2** vida util · **P3** quantas areas ·
   **P4** regras de negocio · **P5** quem mantem.
2. Calculo deterministico: base = mediana(P1, P3, P4); ajustes P2 + P5 (−1/0/+1);
   clamp 0–4; P1 = T0 e imune; duvida → o MENOR tier.
3. Apresente o resultado (o que aplica, o que pula) e **aguarde confirmacao**.
4. Usuario pediu para pular → **T1**, gravado como provisorio ("T1 (provisorio)").
5. **Grave o tier** no arquivo de regras (`Classificacao project-standards: **T3**` no
   `AGENTS.md`; sem arquivo de regras, no `STATUS.md` ou `README.md`). Nenhuma sessao
   futura, em nenhuma IDE, repete a entrevista.

**NAO assuma respostas. Pergunte.**

---

## Referencia de Tiers

| Tier | Tipo | Exemplos | Metodologias |
|------|------|----------|--------------|
| **T0** | Nao-codigo | Relatorio, analise, documento tecnico | Estrutura clara + revisao |
| **T1** | Script / Automacao | Backup, CLI, bot, scraper, ETL simples | TDD basico |
| **T2** | Projeto Pequeno | Landing page, API com 2-3 endpoints, app de 1 tela | SDD leve + TDD |
| **T3** | Projeto Medio | SaaS com 3-5 modulos, app com auth e CRUD | DDD + SDD + BDD + TDD |
| **T4** | Sistema Complexo | ERP, multi-tenant, marketplace | DDD + SDD + BDD + TDD + governanca completa |

### O que cada tier EXIGE e o que PULA

| Artefato / Pratica | T0 | T1 | T2 | T3 | T4 |
|--------------------|----|----|----|----|----|
| Arquivo de regras unico (`AGENTS.md` + apontadores, tier gravado) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Tabela Regra → Trava (com proveta) | ❌ | ❌ | ⚡ | ✅ | ✅ |
| Porta de verificacao unica (exit code confiavel) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Pastas por dominio (DDD) | ❌ | ❌ | ❌ | ✅ | ✅ |
| `GLOSSARIO.md` | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Specs em `/specs/` (template enriquecido) | ❌ | ❌ | ⚡ Inline | ✅ | ✅ |
| Cenarios BDD (dentro da spec ou `.bdd.md`) | ❌ | ❌ | ❌ | ✅ UI | ✅ |
| TDD (RED → GREEN → REFACTOR) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Alerta graduado de tamanho (150/150/200/300) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Decomposicao de monolitos | ❌ | ❌ | ⚡ | ✅ | ✅ |
| `STATUS.md` | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Todo adiado com destino grepavel (`Alocacao: →`) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| `DEBITO_TECNICO.md` (padrao em T2; T3/T4 podem rotear nas specs) | ❌ | ⚡ | ⚡ | ⚡ | ⚡ |
| `IDEIAS.md` com triagem | ❌ | ⚡ | ✅ | ✅ | ✅ |
| `CHANGELOG.md` | ❌ | ❌ | ⚡ | ✅ | ✅ |
| `APRENDIZADOS.md` (pode ficar fora do Git) | ❌ | ❌ | ⚡ | ⚡ | ⚡ |
| Portao de entrada de fase | ❌ | ❌ | ❌ | ✅ | ✅ |
| Auditoria de fim de fase | ❌ | ❌ | ❌ | ✅ | ✅ |
| PDD (modelo usado no STATUS; `/prompts/` opcional) | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Aprovacao humana entre etapas | ❌ | ❌ | ⚡ | ✅ Spec+BDD | ✅ Cada |

**Legenda**: ✅ Obrigatorio · ⚡ Versao minima, se o projeto tiver mais de uma sessao de
trabalho ou outro mantenedor (ex.: STATUS de 10 linhas, porta = um comando de teste); senao,
pule — na duvida, pergunte · ❌ Pular.
Na duvida entre dois tiers, escolha o MENOR — subir depois e facil.

---

## Deteccao de Cenario

| Sinal objetivo | Cenario | Acao |
|----------------|---------|------|
| Sem codigo (pasta vazia, `create-*`, so README/docs) | **NOVO** | Secao A |
| Codigo existe, sem `/specs` nem estrutura por dominio | **LEGADO** | Secao B |
| Existe `/specs`, `STATUS.md`, `AGENTS.md` ou estrutura por dominio | **MANUTENCAO** | Secao C |
| Tier T0 | **DOCUMENTO** | Secao D |

As secoes descrevem o fluxo completo (T4); em tiers menores, pule o que a matriz marca ❌.

```
Tier declarado? ──sim──► confirma em 1 linha ─┐
      │ nao                                    │
      ▼                                        ▼
ENTREVISTA (5 perguntas) → TIER → grava → DETECCAO DE CENARIO
                                   ┌──────────┬──────────┼───────────┐
                                   ▼          ▼          ▼           ▼
                                Novo (A)  Legado (B)  Manut. (C)   Doc (D)
                                   └──────────┴────┬─────┴───────────┘
                                                   ▼
                          Aplica APENAS as etapas do tier (matriz EXIGE/PULA)
```

---

## Secao A: Projeto Novo

**Leia `references/workflows.md` (Secao A) antes do primeiro arquivo.**

### A1. Fundacao (nada de codigo de producao antes de A1.5)

1. **Arquivo de regras** — `AGENTS.md` curto + apontadores, tier gravado
   (`references/agents-md-template.md`).
2. **Glossario** (T3 ⚡ · T4 ✅) — termo novo entra ANTES do codigo.
3. **Context map + pastas por dominio** (T3/T4) — convencao do framework vence a da skill.
4. **Testes + porta de verificacao** — com proveta: um teste quebrado faz a porta falhar.
5. **Plano de implementacao** (T2+) em pedacos (fases em T3/T4), com modelo sugerido, **no repo**.

**Apresente tudo ao usuario para aprovacao antes de prosseguir.**

### A2. Ciclo de Implementacao (para cada pedaco)

```
ETAPA 0.5 — PDD: anuncie modelo/effort; registre o usado no STATUS        (⚡ T3 · ✅ T4)
ETAPA 1 — GLOSSARIO: termos novos? Atualize antes do codigo               (⚡ T3 · ✅ T4)
ETAPA 2 — SPEC: /specs/[nome].md (template enriquecido; T3/T4 com
           "O que esta fase herda")  [PARE — aguarde aprovacao]          (⚡ inline T2 · ✅ T3/T4)
ETAPA 3 — BDD: cenarios DADO/QUANDO/ENTAO na secao propria da spec
           (ou /specs/[nome].bdd.md)  [PARE — aguarde aprovacao]          (✅ T3 UI · ✅ T4)
ETAPA 4 — TDD RED: um teste por cenario (mesmo ID); deve FALHAR
           pelo motivo certo                                              (✅ T1+ · [PARE em T4])
ETAPA 5 — TDD GREEN: codigo MINIMO para passar                            (✅ T1+ · [PARE em T4])
ETAPA 6 — TDD REFACTOR: limpe; confira o alerta de tamanho; rode tudo     (✅ T1+ · [PARE em T4])
ETAPA 7 — VERIFY: rode a porta; liste o que ela NAO cobre e como conferiu (✅ T1+)
ETAPA 8 — CONTINUIDADE: STATUS, adiados com destino, IDEIAS, CHANGELOG,
           APRENDIZADOS (se algo custou tempo)                            (⚡ T1 so STATUS · ✅ T2+)
```

> **Regra de ouro**: nao avance sem completar a etapa atual. Em T4, aprovacao humana tambem
> nas ETAPAS 4, 5 e 6. **Spec × BDD**: a spec e o CONTRATO; o BDD da EXEMPLOS que o instanciam.
> Cada cenario gera >= 1 teste com o mesmo ID. Template em `references/templates-and-examples.md`.

---

## Secao B: Projeto Existente (Legado / Reestruturacao)

**Leia `references/workflows.md` (Secao B) antes de comecar.**

- **B1. Auditoria — sem alterar codigo.** Inventario: arquivos por faixa de tamanho, funcoes
  longas, duplicacao e padroes concorrentes, magic strings, imports circulares, testes (e
  assertivas frouxas), stack declarada x dependencias, regras sem trava, docs que mentem.
  Diagnostico ao usuario → **aguarde aprovacao**.
- **B2. Reestruturacao em fases**: (2) core — regras, glossario, constantes, testes, porta,
  continuidade; (3) migracao por dominio, um modulo por vez, com o padrao de decomposicao
  **Utils → Hooks → Componentes → Shell (~80-130 linhas)** e protocolo TDD (baseline verde,
  rodar a cada extracao); (4) validacao e documentacao.

## Secao C: Manutencao (nova feature em projeto organizado)

Siga o ciclo A2. Antes de editar qualquer arquivo: quem importa, quais testes cobrem, vai
passar do alvo, a spec precisa mudar primeiro. Em T3/T4: **primeira spec de uma fase nova →
portao de entrada antes; ultima entrega da fase → auditoria depois** (secao Governanca).

**Auditoria geral fora do fim de fase** (pedido "audite o projeto", retomada depois de muito
tempo): sem alterar codigo, rode o inventario do B1 e o checklist da auditoria de fase; o
relatorio vai para o repositorio com cada achado → dono (qual entrega resolve) → trava.

## Secao D: Documento / Relatorio (T0)

Objetivo em uma frase, audiencia, estrutura; clareza, evidencias, escaneabilidade,
acionabilidade, versao no cabecalho. Virou codigo (script, automacao, pipeline)? Reclassifique
para T1/T2 e grave o tier novo. Detalhe em `references/workflows.md` (Secao D).

---

## Regras Universais (sempre ativas, conforme o tier)

### Nomenclatura — a convencao do framework vence a da skill

| Escopo | Regra |
|--------|-------|
| Variaveis/funcoes | Ingles, convencao da linguagem (camelCase em JS/TS, snake_case em Python), revela intencao |
| Booleanos | Prefixo `is/has/can/should` (ou equivalente idiomatico) |
| Constantes | SCREAMING_SNAKE_CASE, no modulo compartilhado, na linguagem do projeto (ex.: `src/shared/constants.ts`, `core/constants.py`) |
| Componentes (simbolo) | PascalCase |
| Nome de arquivo | O que o framework e seus geradores usam (kebab-case em Next.js/shadcn: `contact-form.tsx`; snake_case em Python). Sem convencao: PascalCase para componente, camelCase para utilitario |
| Testes | `[nome].test.ts` / `test_[nome].py` ou pasta `__tests__/` — como a stack faz |
| Interface | No idioma do usuario final; codigo, tabelas e colunas em ingles |

### Funcoes

Ate 20 linhas (ideal 5-10) · ate 3 argumentos (preferir 0-2) · ate 2 niveis de aninhamento
(guard clauses) · UMA responsabilidade.

### Tamanho de arquivo — alerta graduado, nao bloqueio

Alvos: **tela/componente 150 · hook 150 · utilidade/rota/controller 200 · teste 300**.
Um script de alerta classifica pelo percentual sobre o alvo — **aviso** 100–110% ·
**atencao** 110–130% · **alto** 130–150% · **critico** >150% (acima de 150% quase sempre sao
duas coisas no mesmo arquivo) — e sai sempre com zero. Passar vinte linhas nao quebra nada;
passar e ninguem ficar sabendo por tres fases, sim. **Excecao**: codigo vendido/gerado (ex.:
pecas do shadcn/ui) numa pasta propria, enquanto nao editado a mao; comportamento proprio mora
num wrapper fora dela. Seguranca, isolamento, tipos e testes **reprovam**. Detalhe:
`references/governance.md`.

### Regra sem trava e intencao, nao regra

Toda regra inegociavel aponta para a maquina que a cobra (teste, script, lint, CI) na tabela
**Regra → Trava** do `AGENTS.md`. Toda trava tem **proveta**: um caso errado de proposito que
prova que ela reprova. Trava que nunca viu vermelho nao conta.

### Porta de verificacao unica

Um comando (`verify.sh` ou equivalente) roda typecheck, lint, testes, build e travas, e o CI
chama o mesmo. Confira o codigo de saida com uma proveta — `npm run x && y` atras de um
wrapper de shell pode mentir. Todo "pronto" lista **o que a porta NAO cobre** (e2e,
migration hospedada, conferencia visual) e como aquilo foi conferido.

### Anti-patterns (bloqueadores)

| ❌ Anti-pattern | ✅ Correcao |
|----------------|------------|
| Codigo sem teste falhando primeiro | PARE. Volte ao RED |
| Codigo sem spec (T2+) / spec desatualizada | Spec primeiro; atualize antes do codigo |
| Arquivo em faixa alta/critica | Decomponha antes de continuar |
| Magic strings | Mova para o modulo de constantes |
| `alert()` / `confirm()` | Toast ou confirmacao na propria tela |
| Logica de negocio em componente de UI | Extraia para hook/utils/servidor |
| Duplicacao de logica | Funcao compartilhada |
| Dois padroes para a mesma preocupacao (erro, validacao, tipo de resultado) | Escolha um, registre no AGENTS.md, migre o outro |
| Import circular | Reestruture dependencias |
| Assertiva frouxa (`not.toBeNull()`, `toBeTruthy()`, erro sem conferir codigo) | Afirme o valor/codigo exato; force o erro e confira |
| Leitura que falha virando "lista vazia" | Propague o erro; a tela mostra o estado de erro |
| Stack declarada no documento que nao esta nas dependencias | Corrija o documento ou instale — no mesmo commit |
| Funcao interna de banco/API exposta a quem chama de fora | Revogue o acesso publico; exponha so o que a spec pede |
| `// TODO` sem destino | `// TODO(→ Fase N)` ou registre o adiado com `Alocacao:` |

### Documento que mente e corrigido no mesmo commit

`STATUS.md`, `AGENTS.md`, specs **e o plano**. Divergencia entre documento e codigo: o codigo
manda, e o documento e corrigido quando a divergencia e percebida — trecho do plano superado
por uma spec ganha emenda curta apontando a spec. Doc desatualizada e pior que doc ausente.

### Onde as coisas moram

- **No repositorio**: plano, specs, decisoes, relatorios de auditoria, STATUS, regras.
  Nada essencial so na pasta da ferramenta de IA (some, e o STATUS fica citando o vazio).
- **Fora do repositorio do produto**: skills, agentes e ferramentas de IA.
- **IDs de regra estaveis**: regra nova entra no fim ou como principio sem numero. Nunca
  renumere — quebra referencias em codigo, testes e CHANGELOG.

### Quando travar

Duas tentativas falhas seguidas → **pare**. Consulte o historico de aprendizados, escreva o
diagnostico (o que acontece, o que foi tentado, o que esta ambiguo na spec). Duas falhas
indicam spec ruim, nao codigo dificil.

### Dono nao programador

Cada aprovacao explica em linguagem simples o que muda para quem usa e diz **exatamente o que
testar na tela** (onde abrir, o que clicar, o que deve e o que nao pode aparecer).

### Rastreabilidade (T2+; em T0/T1 so o que a matriz marcar)

Apos qualquer modificacao: porta verde (T1+) · glossario (T3+) · specs (T2+) · CHANGELOG, uma
linha por mudanca (T2+) · STATUS (T2+) · todo adiado com destino (T2+).

### Economia de tokens

Modulo isolado (a IA le so a pasta do dominio) · nome de arquivo = responsabilidade · arquivos
pequenos (ler 80 linhas, nao 800) · constantes centralizadas · teste perto do codigo.

---

## Continuidade entre sessoes e IDEs

O repositorio e a unica memoria compartilhada entre IDEs. No inicio da sessao, leia na ordem
do `AGENTS.md` ("Antes de tocar em qualquer coisa"); ao **terminar qualquer sessao** — mesmo
interrompida por cota — atualize o `STATUS.md`.

| Arquivo | Responde | Limite | Poda |
|---------|----------|--------|------|
| `STATUS.md` | Onde paramos e onde retomo? | ~100 linhas | Retrato, nao diario; "concluido" antigo → CHANGELOG |
| Adiados (`DEBITO_TECNICO.md` ou tabelas das specs) | O que ficou e para onde vai? | — | Resolvido sai; todo item com `Alocacao: →` |
| `IDEIAS.md` | Que ideia espera a hora certa? | ~15 linhas por entrada | Virou spec ou foi descartada → sai |
| `APRENDIZADOS.md` (opcional) | Como ja tropecamos? | — | Padrao 3x vira trava |
| `CHANGELOG.md` | O que mudou? | uma linha por mudanca | Ordem reversa; arquivar > 6 meses |

- **Adiado sem destino e promessa que ninguem recolhe**: `Alocacao: → Fase N — motivo` ou
  `→ sem fase — motivo`, grepavel, onde o portao de entrada consiga achar. Escreva o rotulo
  no idioma do projeto (com ou sem acento) e busque pelos dois: `Aloca[cç][aã]o:`.
- **Ideia so entra com triagem** (4 campos): o que plano/specs ja dizem (conflito e duplicata
  nomeados) · Alocacao · custo de adiar · aprovacao humana so se mudar escopo de fase.
- **Orcamento de leitura (T3/T4)**: meca o que e obrigatorio ler ao abrir a sessao; nada e lido
  duas vezes (o arquivo de regras ja entra sozinho em varias IDEs).
- **Fonte da verdade do historico = CHANGELOG + git**: podar os arquivos ativos nao perde nada.

Templates em `references/templates-and-examples.md`; detalhe em `references/governance.md`.

---

## Governanca de Fase (T3/T4)

**Leia `references/governance.md` antes de abrir ou fechar uma fase.**

- **Portao de entrada** — antes da spec de uma fase nova, varra specs anteriores, `IDEIAS.md`
  e debito por tudo alocado a ela (`→ Fase N`, `Alocacao: → Fase N`) e releia a secao do plano
  com emendas. O resultado entra em "O que esta fase herda". Automatize com um script.
- **Auditoria de fim de fase** — depois da ultima entrega, antes da primeira linha da fase
  seguinte. Checklist: regra sem trava · trava de um lado so · teste verde pelo motivo errado
  · permissao ampla onde devia ser estreita · guarda que varre menos que promete · consulta
  confiando em filtro implicito · documento que o codigo nao sustenta · travas rodadas com
  proveta · aprendizados da fase relidos. **Toda constatacao vira teste ou trava, nunca
  paragrafo.**
- **Sistemas multi-inquilino**: suite de isolamento como definicao de pronto e teste de
  conformidade sobre o catalogo do banco que cobra toda tabela/funcao FUTURA (padrao opcional
  no fim de `references/governance.md`).

---

## Sugestao de Modelo e Effort

Antes de cada pedaco, anuncie no chat o modelo + effort sugeridos e a alternativa economica;
registre a sugestao no plano/spec e o modelo **usado** no STATUS. Regra geral: **planejar**
(plano, spec de fase, auditoria, decisao irreversivel) pede o modelo de raciocinio mais forte;
**executar** pede um modelo forte e mais barato; **mecanico** pede o mais barato.
**Leia `references/model-routing.md`** para a tabela atual (ela envelhece — confira o que o
harness oferece hoje). Se o harness nao expoe troca de modelo, pule a sugestao.

## PDD — Prompts como Artefatos (opcional)

Quando a spec ja e o artefato de geracao, PDD se reduz a registrar **modelo + effort usados**
no historico do `STATUS.md` (ou na secao de correcoes da spec): ✅ T4 · ⚡ T3 · ❌ T0–T2.
Arquivos em `/prompts/[pedaco].md` (objetivo, contexto, modelo+effort, criterio de parada) so
se o projeto quiser, versionados no mesmo commit do codigo — e nunca ferramenta de IA no repo.

---

## Checklists Rapidos

### Ao abrir a sessao
- [ ] Tier declarado? (senao, entrevista)
- [ ] Ler STATUS → AGENTS (se a IDE nao carregou) → APRENDIZADOS (se existir) → GLOSSARIO → spec atual
- [ ] Rodar a porta de verificacao — algo quebrou desde a ultima sessao?
- [ ] Primeira spec de fase nova? Portao de entrada antes (T3/T4)

### Antes de codar (conforme o tier)
- [ ] Glossario atualizado? (T3/T4)
- [ ] Spec aprovada, com "O que esta fase herda" quando abre fase? (T2+ / T3+)
- [ ] Cenarios BDD aprovados? (T3/T4)
- [ ] Teste vermelho pelo motivo certo? (T1+)

### Antes de dizer "pronto" (conforme o tier)
- [ ] Porta de verificacao verde, exit code conferido? (T1+)
- [ ] O que a porta NAO cobre foi listado e conferido? (T1+)
- [ ] Nenhum arquivo em faixa alta/critica sem plano de decomposicao? (T2+)
- [ ] Regra nova tem trava, e a trava tem proveta? (T3+)
- [ ] Todo adiado com `Alocacao: →`; nenhum `// TODO` sem destino? (T2+)
- [ ] Documentos que o codigo desmentiu corrigidos neste commit — inclusive o plano? (T2+)
- [ ] O que o dono deve testar na tela, em linguagem simples? (T2+)
- [ ] STATUS.md atualizado (e APRENDIZADOS, se algo custou tempo)? (T1+ / opcional)

### Ao fechar uma fase (T3/T4)
- [ ] Auditoria de fim de fase feita; cada constatacao virou teste ou trava
- [ ] Relatorio curto da auditoria (achado → trava) no repositorio
