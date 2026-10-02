---
name: project-standards
description: >
  Use this skill when starting a NEW project, onboarding an EXISTING codebase, doing a broad
  restructuring (multiple files/modules), or defining architecture. Trigger words: "boas praticas",
  "organizar projeto", "estruturar projeto", "padrao de projeto", "reestruturar", "projeto novo",
  "iniciar projeto", "scaffold", "arquitetura limpa", "clean architecture", "project setup".
  Do NOT trigger for a single-file/function refactor ("refatorar esta funcao", "renomear este arquivo").
  If the user asks to skip the interview, default to tier T1. Enforces DDD + SDD + BDD + TDD + PDD
  methodology for well-structured, auditable, token-efficient codebases.
---

# Project Standards — Arquitetura Limpa & Boas Praticas

> Skill agnostica para garantir que qualquer projeto de codigo siga padroes profissionais
> de organizacao, modularidade e testabilidade. Funciona como um **arquiteto de software
> automatico** que guia o agente desde o setup inicial ate a manutencao continua.

---

## Por que esta skill existe

Projetos que crescem sem padrao viram caos: arquivos gigantes, logica duplicada,
acoplamento alto, manutencoes que quebram tudo. A consequencia direta para IA:
**desperdicio de tokens** lendo contexto desnecessario e gerando codigo que colide
com partes desconhecidas do sistema.

Esta skill resolve isso aplicando 5 metodologias de forma integrada:

| Metodologia | Papel |
|-------------|-------|
| **DDD** | Organiza por dominio de negocio, cria vocabulario comum |
| **SDD** | Especifica ANTES de codar — contrato claro |
| **BDD** | Descreve comportamento em linguagem humana |
| **TDD** | Garante que cada peca funciona (RED → GREEN → REFACTOR) |
| **PDD** | Governa a comunicacao com a IA — prompts como artefatos |

---

## Passo Zero: Entrevista de Descoberta (OBRIGATORIO)

Ao ativar esta skill, **ANTES de qualquer acao**, conduza uma entrevista rapida
com o usuario para classificar o projeto. Isso evita aplicar cerimonia demais em
coisas simples ou de menos em sistemas complexos.

### Como conduzir

Faca as 5 perguntas abaixo ao usuario. Use `AskUserQuestion` (ou a tool equivalente
do harness) com as 5 perguntas em uma unica chamada; se indisponivel, liste as 5
perguntas numeradas no chat e aguarde as respostas. Adapte a linguagem ao tom do usuario.

**NAO pule a entrevista. NAO assuma respostas. Pergunte.**

---

### Pergunta 1 — O que voce vai construir?

> Isso me ajuda a entender o tipo de entregavel.

| Resposta | Sinal |
|----------|-------|
| Um script, automacao ou ferramenta de linha de comando | → T1 |
| Uma pagina, site simples ou API pequena | → T2 |
| Um app/sistema com login, CRUD e algumas telas | → T3 |
| Um sistema grande com muitos modulos (ERP, marketplace, SaaS) | → T4 |
| Um relatorio, analise de dados ou documento tecnico | → T0 (sem metodologia de codigo) |
| Um pipeline de dados ou ETL | → T1 ou T2 |
| Nao sei ainda, quero explorar | → T1 (prototipo, sobe depois se precisar) |

---

### Pergunta 2 — Qual a expectativa de vida deste projeto?

> Prototipo descartavel nao precisa de cerimonia. Codigo que vai durar precisa.

| Resposta | Ajuste |
|----------|--------|
| Descartavel / prova de conceito / aprendizado | Reduzir 1 tier |
| Vai durar semanas/meses | Manter tier |
| Vai durar anos e crescer | Aumentar 1 tier |

---

### Pergunta 3 — Quantas areas diferentes o projeto tem?

> "Areas" = modulos, dominios, contextos que fazem coisas distintas.
> Ex: "Usuarios + Pagamentos + Estoque" = 3 areas.

| Resposta | Sinal |
|----------|-------|
| So uma coisa (1 responsabilidade) | → T1 |
| 2-3 areas relacionadas | → T2 ou T3 |
| 4+ areas distintas | → T3 ou T4 |

---

### Pergunta 4 — Tem regras de negocio?

> Regras de negocio = calculos, validacoes, permissoes, workflows, condicoes.
> "Se o cliente e VIP, desconto de 10%" e uma regra de negocio.

| Resposta | Sinal |
|----------|-------|
| Nao, e bem direto | → T1 |
| Poucas e simples | → T2 |
| Sim, varias | → T3 |
| Complexas, com excecoes e dependencias | → T4 |

---

### Pergunta 5 — Quem vai manter este codigo depois?

> Se so voce vai mexer uma vez, nao precisa de tanta documentacao.
> Se outras pessoas ou IAs vao trabalhar nisso, a organizacao paga dividendos.

| Resposta | Ajuste |
|----------|--------|
| Ninguem (uso unico) | Reduzir 1 tier |
| So eu | Manter tier |
| Eu e IAs em sessoes futuras | Aumentar 1 tier |
| Equipe / multiplas pessoas | Aumentar 1 tier |

---

### Calculando o Tier Final

Converta cada resposta em um numero e combine (deterministico — sem "mediana de labels"):

1. **Sinais numericos** (P1, P3, P4): T0=0, T1=1, T2=2, T3=3, T4=4. Intervalo ("T2 ou T3") → use o MENOR.
2. **Base** = mediana dos 3 sinais (P1, P3, P4).
3. **Ajustes** (P2 e P5): Aumentar = +1, Manter = 0, Reduzir = -1. Some os dois.
4. **Resultado** = clamp(base + ajustes, 0, 4).
5. **T0 imune**: se P1 = T0, resultado = T0 (ignore os ajustes; se virar codigo, reavalie via Secao D3).
6. **Desempate**: na duvida entre dois tiers, escolha o MENOR.

Exemplos:

| P1 | P2 | P3 | P4 | P5 | Conta | Resultado |
|----|----|----|----|----|-------|-----------|
| T2 | Aumentar | T2 | T4 | Manter | mediana(2,2,4)=2 → 2+1+0=3 | **T3** |
| T1 | Manter | T1 | T2 | Manter | mediana(1,1,2)=1 → 1+0+0=1 | **T1** |

Apresente o resultado ao usuario:

```
📋 Resultado da Entrevista:
- Tipo: [resposta P1]
- Vida util: [resposta P2]
- Areas: [resposta P3]
- Regras: [resposta P4]
- Manutencao: [resposta P5]

→ Tier classificado: T[X] — [nome do tier]
→ Metodologias que vou aplicar: [lista]
→ O que vou PULAR: [lista]

Concorda ou quer ajustar?
```

**Aguarde confirmacao antes de prosseguir.**

---

## Referencia de Tiers

| Tier | Tipo | Exemplos | Metodologias |
|------|------|----------|--------------|
| **T0** | Nao-codigo | Relatorio, analise, documento tecnico | Estrutura clara + revisao |
| **T1** | Script / Automacao | Script de backup, CLI tool, bot, scraper, ETL simples | TDD basico |
| **T2** | Projeto Pequeno | Landing page, API com 2-3 endpoints, app de 1 tela | SDD (specs leves) + TDD |
| **T3** | Projeto Medio | SaaS com 3-5 modulos, app com auth e CRUD | DDD + SDD + BDD + TDD |
| **T4** | Sistema Complexo | ERP, multi-tenant, marketplace | DDD + SDD + BDD + TDD + PDD (tudo) |

### O que cada tier EXIGE e o que PULA

| Artefato / Pratica | T0 | T1 | T2 | T3 | T4 |
|--------------------|----|----|----|----|----| 
| Estrutura de pastas por dominio (DDD) | ❌ | ❌ | ❌ | ✅ | ✅ |
| GLOSSARIO.md | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Pasta /specs/ com especificacoes | ❌ | ❌ | ⚡ Inline | ✅ | ✅ |
| Cenarios BDD (DADO/QUANDO/ENTAO) | ❌ | ❌ | ❌ | ✅ UI | ✅ |
| TDD (RED → GREEN → REFACTOR) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Limite de linhas (view 150 / demais 200 / teste 300) | ❌ | ⚡ 200 | ✅ | ✅ | ✅ |
| CHANGELOG.md | ❌ | ❌ | ⚡ | ✅ | ✅ |
| STATUS.md | ❌ | ⚡ | ✅ | ✅ | ✅ |
| DEBITO_TECNICO.md | ❌ | ⚡ | ✅ | ✅ | ✅ |
| IDEIAS.md | ❌ | ⚡ | ✅ | ✅ | ✅ |
| PDD (prompts como artefatos) | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Decomposicao de monolitos | ❌ | ❌ | ⚡ Se acima do limite | ✅ | ✅ |
| Aprovacao humana entre etapas | ❌ | ❌ | ⚡ | ✅ Spec+BDD | ✅ Cada |

**Legenda**: ✅ Obrigatorio | ⚡ Adaptado/Opcional | ❌ Pular

> **Regra**: na duvida entre dois tiers, escolha o MENOR. Subir depois e facil.

---

## Deteccao de Cenario

Apos confirmar o tier com o usuario, identifique o cenario por sinais objetivos:

| Sinal objetivo | Cenario | Acao |
|----------------|---------|------|
| Sem arquivos de codigo (pasta vazia, `npx create-*`, ou so README/docs) | **NOVO PROJETO** | Ir para Secao A |
| Existe codigo-fonte, mas sem `/specs` nem estrutura por dominio | **PROJETO LEGADO** | Ir para Secao B |
| Existe `/specs` OU `STATUS.md` OU estrutura por dominio | **MANUTENCAO** | Ir para Secao C |
| Tier T0 (nao-codigo) | **DOCUMENTO/RELATORIO** | Ir para Secao D |

> **Importante**: as Secoes A, B e C descrevem o fluxo COMPLETO (T4).
> Para tiers menores, **pule as etapas marcadas como ❌ na tabela acima**.
> Exemplo: projeto T1 → va direto para setup de testes + TDD, sem glossario nem specs.

---

## Fluxo Visual Completo

```
ENTREVISTA DE DESCOBERTA (5 perguntas)  →  TIER T0-T4  →  usuario confirma
                                                              │
                                                              ▼
                                                     DETECCAO DE CENARIO
                                   ┌───────────────┼───────────────┬───────────────┐
                                   ▼               ▼               ▼               ▼
                                 Novo (A)      Legado (B)    Manutencao (C)   Doc (D)
                                   └───────────────┼───────────────┴───────────────┘
                                                   ▼
                          Aplica APENAS as etapas do tier (matriz EXIGE/PULA)

TIER:     T0 = Secao D (doc)            T1 = Setup + TDD
          T2 = Spec leve + TDD          T3 = DDD + SDD + BDD + TDD
          T4 = DDD + SDD + BDD + TDD + PDD

CENARIO:  A = novo · B = legado · C = manutencao · D = documento
```

---

## Secao A: Projeto Novo (Greenfield)

### A1. Fundacao (antes de qualquer codigo)

Execute estes passos na ordem. **NAO pule etapas. NAO gere codigo de producao antes do passo A4.**

#### Passo A1.1 — Glossario (Linguagem Ubiqua)
Crie `GLOSSARIO.md` na raiz do projeto com os termos de negocio (template completo de 4
colunas em `references/templates-and-examples.md`):

```markdown
# Glossario — Linguagem Ubiqua

| Termo | Definicao | Contexto | Termo no Codigo |
|-------|-----------|----------|-----------------|
| [termo] | [definicao clara] | [contexto/modulo onde se aplica] | [identificador em ingles] |
```

**Regras**:
- `Termo no Codigo` = identificador em ingles (camelCase) usado no codigo.
- Todo nome de variavel, funcao, tabela e rota DEVE usar o `Termo no Codigo` correspondente.
- A coluna `Contexto` define a fronteira do modulo (1 contexto = 1 pasta de dominio).
- Se surgir um termo novo, atualize o glossario ANTES de usar no codigo.

#### Passo A1.2 — Context Map + Estrutura de Pastas (DDD pragmatico)

Antes de criar pastas, liste os **contextos limitados** (1 contexto = 1 dominio) usando a
coluna `Contexto` do glossario como fronteira:

```markdown
# Context Map

| Contexto | Responsabilidade | Depende de |
|----------|------------------|------------|
| Vendas | pedidos, faturas | Contatos |
| Contatos | clientes | — |
```

Organize por **dominio de negocio**, NAO por tipo tecnico.

```
# ❌ ERRADO (tecnico)          # ✅ CORRETO (dominio)
src/                            src/
  controllers/                    auth/
  models/                          hooks/
  views/                           components/
  services/                        utils/
  utils/                           __tests__/
                                  orders/
                                    hooks/
                                    components/
                                    utils/
                                    __tests__/
```

**Principios da estrutura**:
- Cada modulo/dominio contem TUDO que precisa (hooks, components, utils, tests)
- Arquivos compartilhados vivem em `lib/` ou `shared/` — SO quando usados por 2+ dominios
- Um dominio vira subdominio quando uma parte tem fronteira e regras proprias
- Constantes globais em `lib/constants.js` (nunca magic strings); um literal vira constante global quando usado em 2+ arquivos ou quando e rota/chave/config
- Utilitarios puros (sem side effects) em `lib/utils/`

#### Passo A1.3 — Configuracao de Testes
- Configure o framework de testes adequado a stack (Vitest, Jest, Pytest, etc.)
- Crie um teste trivial (`1 + 1 = 2`) para validar o setup
- Rode e confirme que passa

#### Passo A1.4 — Plano de Implementacao
Divida o projeto em pedacos pequenos, ordenados por dependencia:

```markdown
# Plano de Implementacao

> 💡 Sugestao de modelo: [Modelo] [Effort] — alternativa economica: [Modelo] [Effort]

## Pedaco 1: [nome]
- Dependencias: nenhuma
- Cenarios de teste: [lista]
- 💡 Modelo sugerido: [Modelo] [Effort]

## Pedaco 2: [nome]
- Dependencias: Pedaco 1
- Cenarios de teste: [lista]
- 💡 Modelo sugerido: [Modelo] [Effort]
```

**Apresente tudo ao usuario para aprovacao antes de prosseguir.**

Anuncie a sugestao de modelo no chat antes de iniciar cada pedaco (ver "Sugestao de Modelo e Effort").

---

### A2. Ciclo de Implementacao (para cada pedaco)

Para CADA pedaco aprovado, siga o fluxo completo. Cada ETAPA mostra a aplicabilidade por tier
(✅ obrigatorio · ⚡ adaptado · ❌ pular — conforme a matriz):

```
ETAPA 0.5 — PDD: Registre prompt + modelo + effort em /prompts/[pedaco].md   (⚡ T3 · ✅ T4)
ETAPA 1 — GLOSSARIO: Termos novos? Atualize GLOSSARIO.md                      (⚡ T3 · ✅ T4)
ETAPA 2 — SPEC: Crie /specs/[nome].md
           → Objetivo, Inputs, Outputs, Regras, Erros, Criterios de Aceite
           [PARE — aguarde aprovacao]                                         (⚡ inline T2 · ✅ T3/T4)
ETAPA 3 — BDD: Cenarios DADO/QUANDO/ENTAO baseados na spec, em /specs/[nome].bdd.md
           [PARE — aguarde aprovacao]                                         (✅ T3 UI · ✅ T4)
ETAPA 4 — TDD RED: Testes automatizados dos cenarios. Rode — devem FALHAR     (✅ T1+ · [PARE em T4])
ETAPA 5 — TDD GREEN: Codigo MINIMO para passar                                (✅ T1+ · [PARE em T4])
ETAPA 6 — TDD REFACTOR: Limpe o codigo. Rode todos os testes                  (✅ T1+ · [PARE em T4])
ETAPA 7 — VERIFY: Suite COMPLETA. Mostre resultado                            (✅ T1+)
ETAPA 8 — CONTINUIDADE: Atualize STATUS.md / DEBITO_TECNICO.md / IDEIAS.md    (⚡ T1 so STATUS · ✅ T2+)
```

> **Regra de ouro**: NAO avance para a proxima etapa sem completar a atual.
> Em T4, aguarde aprovacao humana tambem nas ETAPAS 4, 5 e 6 (linha "Aprovacao humana" da matriz).
> **Spec × BDD**: a spec descreve o CONTRATO (inputs/outputs/regras/erros); o BDD da EXEMPLOS concretos
> (DADO/QUANDO/ENTAO) que instanciam a spec. Cada cenario BDD deve gerar >=1 teste TDD com o mesmo ID.

---

## Secao B: Projeto Existente (Legado / Reestruturacao)

### B1. Auditoria (Fase 1 — Analise)

**NAO altere codigo nesta fase.** Apenas analise e documente.

#### Passo B1.1 — Inventario
Levante e documente:

| Item | Como verificar |
|------|----------------|
| Arquivos acima do limite do tipo (view 150 / demais 200 / teste 300) | Listar todos — candidatos a refatoracao |
| Funcoes > 20 linhas | Candidatas a extracao |
| Duplicacao de logica | Buscar patterns repetidos |
| Magic strings/numbers | Buscar literais hardcoded |
| Acoplamento circular | Mapear imports cruzados |
| Testes existentes | Quantidade e cobertura |
| Documentacao | CHANGELOG, README, specs? |

#### Passo B1.2 — Diagnostico
Apresente ao usuario:

```markdown
# Diagnostico do Projeto

## Saude Geral
- Total de arquivos: X
- Arquivos acima de 200 linhas: Y (lista)
- Cobertura de testes: Z%
- Documentacao: [status]

## Problemas Criticos
1. [problema] — [impacto] — [arquivo(s)]

## Divida Tecnica
1. [item] — [prioridade]

## Proposta de Nova Estrutura
[arvore de pastas proposta seguindo DDD]
```

**Aguarde aprovacao antes de prosseguir.**

---

### B2. Reestruturacao (Fases 2-4)

Execute em fases sequenciais, validando cada uma:

#### Fase 2 — Core e Configuracao
- Crie `GLOSSARIO.md` com termos do dominio
- Crie `lib/constants.js` para rotas e chaves globais
- Configure framework de testes (se ausente)
- Crie helpers/wrappers compartilhados
- Crie `CHANGELOG.md`, `STATUS.md`, `DEBITO_TECNICO.md` e `IDEIAS.md` (T2+)

#### Fase 3 — Migracao por Dominio (um modulo por vez)
Para cada modulo, aplique o **Padrao de Decomposicao**:

```
ARQUIVO MONOLITO (acima do limite do seu tipo)
        │
        ├── Extrair: Logica pura → utils/[nome]Utils.js
        │     (calculos, formatacao, constantes, validacoes)
        │
        ├── Extrair: Estado e side effects → hooks/use[Nome].js
        │     (fetch, submit, state management)
        │
        ├── Extrair: UI repetitiva → components/[SubComponente].jsx
        │     (cada secao visual vira componente proprio)
        │
        └── Manter: Shell orquestrador (~80-130 linhas)
              (importa hooks e componentes, compoe a tela)
```

**Limites inegociaveis**:

| Tipo de arquivo | Limite maximo |
|-----------------|---------------|
| Componente de View (React/Vue/etc) | 150 linhas |
| Hook / Composable | 200 linhas |
| Arquivo de utilidades | 200 linhas |
| Rota de API / Controller | 200 linhas |
| Arquivo de testes | 300 linhas |

Se ultrapassar, decomponha seguindo o padrao acima.

**Protocolo TDD para refatoracao**:
1. Rode testes existentes — DEVEM passar (baseline)
2. Extraia logica pura para `utils/` — rode testes
3. Extraia hooks — rode testes
4. Extraia subcomponentes — rode testes
5. Suite completa — todos passando, ZERO regressao

#### Fase 4 — Validacao e Documentacao
- Suite completa passando
- CHANGELOG atualizado
- GLOSSARIO atualizado
- Specs atualizadas (se existirem)
- STATUS.md / DEBITO_TECNICO.md / IDEIAS.md atualizados
- Debito tecnico documentado com `// TODO`

---

## Secao C: Manutencao (Nova Feature em Projeto Organizado)

Siga o ciclo da Secao A2 (ETAPAS 0.5-8) para cada nova funcionalidade.

Adicionalmente, antes de editar QUALQUER arquivo:

| Verificacao | Acao |
|-------------|------|
| Quem importa este arquivo? | Checar dependentes |
| Quais testes cobrem isso? | Rodar antes de editar |
| Vai ultrapassar o limite do tipo? | Planejar decomposicao |
| Tem spec? | Atualizar spec PRIMEIRO se requisito mudou |

---

## Secao D: Documento / Relatorio (Tier T0)

Para entregaveis que nao sao codigo (relatorios, analises, documentos tecnicos),
as metodologias de codigo nao se aplicam, mas boas praticas de estrutura sim.

### D1. Estrutura do Documento

Antes de escrever, defina:

1. **Objetivo**: o que este documento responde em UMA frase?
2. **Audiencia**: quem vai ler? (tecnico, executivo, misto)
3. **Estrutura**: secoes principais com topicos de cada uma

### D2. Boas Praticas

| Pratica | Como aplicar |
|---------|-------------|
| Clareza | Uma ideia por paragrafo. Frases curtas |
| Evidencias | Dados e referencias, nao opinioes |
| Escaneabilidade | Headers, tabelas, bullet points |
| Acionabilidade | Cada secao termina com "proximo passo" ou conclusao |
| Versionamento | Se o documento vai evoluir, adicione data e versao no cabecalho |

### D3. Quando um documento vira codigo

Se durante a elaboracao do documento perceber que precisa de:
- Scripts de processamento de dados
- Automacoes de geracao
- Queries ou pipelines

→ Reclassifique para T1 ou T2 e aplique as secoes correspondentes.

---

## Regras Universais (sempre ativas)

### Nomenclatura

| Escopo | Regra |
|--------|-------|
| Variaveis/funcoes | Ingles, camelCase, revela intencao |
| Booleanos | Prefixo `is/has/can/should` |
| Constantes | SCREAMING_SNAKE_CASE |
| Componentes | PascalCase |
| Arquivos de componente | PascalCase.jsx/tsx |
| Arquivos utilitarios | camelCase.js/ts |
| Testes | `[nome].test.js` ou `__tests__/[nome].test.js` |

### Funcoes

| Regra | Limite |
|-------|--------|
| Tamanho maximo | 20 linhas (ideal: 5-10) |
| Argumentos | Maximo 3 (preferir 0-2) |
| Aninhamento | Maximo 2 niveis (usar guard clauses) |
| Responsabilidade | UMA coisa bem feita |

### Anti-patterns (bloqueadores)

| ❌ Anti-pattern | ✅ Correcao |
|----------------|------------|
| Codigo sem teste falhando primeiro | PARE. Volte ao RED |
| Codigo sem spec | PARE. Crie a spec primeiro (T2+) |
| Arquivo acima do limite do tipo | Decomponha antes de continuar |
| Magic strings | Mova para constants |
| `alert()` / `confirm()` | Use sistema de toasts/modais |
| Logica de negocio em componente UI | Extraia para hook ou utils |
| Duplicacao de logica | Extraia para funcao compartilhada |
| Import circular | Reestruture dependencias |
| Spec desatualizada | Atualize spec ANTES do codigo (T2+) |

### Rastreabilidade

> **Aplicavel a partir de T2.** Em T0/T1, aplique apenas o que a matriz "EXIGE/PULA" marcar
> (spec, CHANGELOG, STATUS, DEBITO e IDEIAS sao ❌ ou ⚡ em T0/T1).

Apos QUALQUER modificacao de codigo:

1. **Testes** — suite completa passando (T1+)
2. **Glossario** — atualizado se termos novos surgiram (T3+)
3. **Specs** — atualizadas se requisitos mudaram (T2+)
4. **CHANGELOG.md** — registrar o que mudou, quando e onde (T2+)
5. **STATUS.md** — atualizar estado (concluido / em andamento / falta) (T2+)
6. **DEBITO_TECNICO.md** — registrar o que ficou pendente (T2+)

### Economia de Tokens

A arquitetura DEVE ser desenhada para que a IA localize arquivos exatos
instantaneamente. Isso significa:

- **Isolamento**: cada modulo contem tudo que precisa
- **Nomes descritivos**: nome do arquivo = responsabilidade
- **Arquivos pequenos**: ler 80 linhas e NOT 800
- **Constantes centralizadas**: uma fonte de verdade para rotas, chaves, configs
- **Colocation**: teste proximo do codigo que testa

---

## Artefatos de Continuidade (STATUS / DEBITO / IDEIAS)

Estes tres arquivos vivem na raiz do projeto e sao a **memoria entre sessoes**. No inicio de cada
sessao, a IA le-os para retomar exatamente de onde parou, sem reexplorar o codigo.

| Arquivo | Responde a pergunta | Atualizado quando |
|---------|---------------------|-------------------|
| `STATUS.md` | "O que ja foi feito e onde eu retomo?" | A cada entrega e ao final de cada sessao |
| `DEBITO_TECNICO.md` | "O que ficou pendente e precisa ser revisto?" | Sempre que algo nao coube agora |
| `IDEIAS.md` | "Que ideias surgiram e quando implementar?" | Sempre que o usuario mencionar uma ideia |

### Regras de uso

1. **Criar** no fim do primeiro ciclo (A1 ETAPA 8 / B2 Fase 2), ou ao detectar projeto ja existente. **A partir de T2**; em T1, crie apenas `STATUS.md` se houver >1 sessao.
2. **Retomada**: a PRIMEIRA acao da IA em um projeto existente e ler `STATUS.md`, depois `DEBITO_TECNICO.md` e `IDEIAS.md` — antes de tocar em codigo.
3. **Rastreabilidade**: `// TODO` inline marca o ponto no codigo; `DEBITO_TECNICO.md` centraliza o backlog. Um nao substitui o outro.
4. **Nao duplicar** o que `CHANGELOG.md`, `GLOSSARIO.md` ou as specs ja registram.

### Controle de Crescimento (anti-bloat)

Sem controle, estes arquivos crescem sem limite e comem contexto em toda retomada. Limites:

| Arquivo | Limite maximo | Quando passar do limite |
|---------|---------------|-------------------------|
| `STATUS.md` | ~100 linhas | Manter SO o estado atual; "Concluido" antigo vai para `CHANGELOG.md` |
| `DEBITO_TECNICO.md` | ~50 linhas | Resolver e REMOVER itens antigos (resolucao registrada no CHANGELOG) |
| `IDEIAS.md` | ~50 linhas | Descartar ou implementar ideias antigas e REMOVER (implementada → CHANGELOG) |
| `CHANGELOG.md` | ~100 linhas | Ordem reversa; arquivar entradas > 6 meses em `CHANGELOG-YYYY.md` |

Regras de poda:

1. `STATUS.md` e **retrato, nao diario** — "Concluido" guarda so o ultimo marco (1-5 linhas).
2. `DEBITO_TECNICO.md` tem **ciclo de vida** — resolvido = remove a linha; nunca tocado por muito tempo = questionar se ainda vale manter.
3. `IDEIAS.md` **nao acumula** — apos analise, cada ideia vira "aprovada" (vira pedaco no plano) ou "descartada" (remove).
4. **Fonte da verdade do historico = `CHANGELOG.md` + git** — podar dos arquivos ativos NAO e perder informacao.
5. `CHANGELOG.md` em **ordem reversa** (mais recente no topo); arquivar entradas com > 6 meses em `CHANGELOG-YYYY.md`.

> **Budget alvo**: ler os 3 arquivos + `CHANGELOG.md` na retomada deve custar ~centenas de tokens.
> Templates em `references/templates-and-examples.md`.

---

## Sugestao de Modelo e Effort

Para cada tarefa, a IA sugere o **modelo** (Claude ou Codex) e o **effort** (esforco de raciocinio)
mais adequados, equilibrando **qualidade de execucao** e **economia de tokens**. A sugestao DEVE ser
anunciada no chat e registrada (no plano ou na spec), para o usuario trocar antes de rodar.

### Valores reais de effort (por harness)

| Harness | Effort disponivel |
|---------|-------------------|
| Claude Code | `low` · `medium` · `high` · `xhigh` · `max` (+ modos **Fast** `/fast` e **Ultracode** — custo de token irrestrito) |
| Codex | `low` · `medium` · `high` |

### Tabela por tier (use SO se a tarefa nao estiver na tabela por tipo)

| Tier | Sugestao (qualidade) | Sugestao (economia) |
|------|----------------------|---------------------|
| T0 | Claude Sonnet 5.5 · medium | Claude Haiku 4.5 · low |
| T1 | Claude Sonnet 5.5 · medium | Claude Haiku 4.5 · low |
| T2 | Claude Sonnet 5.5 · high | Claude Sonnet 5.5 · medium |
| T3 | Claude Opus 5.5 · medium | Claude Sonnet 5.5 · high |
| T4 | Claude Opus 5.5 · high | Claude Opus 5.5 · medium / Codex Sol 6.1 · medium |

### Tabela por tipo de tarefa (TEM PRECEDENCIA sobre a por tier)

| Tarefa | Sugestao |
|--------|----------|
| Boilerplate / setup / testes triviais | Claude Haiku 4.5 · low |
| Escrever spec / cenarios BDD | Claude Sonnet 5.5 · medium |
| TDD — escrever testes | Claude Sonnet 5.5 · medium |
| Implementacao complexa / raciocinio pesado | Claude Opus 5.5 · high (alt. Codex Sol 6.1 · medium) |
| Refatoracao de monolito / arquitetura | Claude Opus 5.5 · high |
| Revisao de codigo | Claude Sonnet 5.5 · high |

### Regra geral (nao precisa decorar a tabela)

Quanto mais **complexo, arriscado ou irreversivel**, mais forte o modelo e maior o effort.
Quanto mais **mecanico ou repetitivo**, mais barato e rapido. Reserve `xhigh`/`max`/Ultracode
para raciocinio critico ou irrecuperavel.

### Como informar

1. **No chat** (antes de iniciar cada pedaco), em formato fixo:

   > 💡 Sugestao de modelo para esta tarefa: **Opus 5.5 · high** (alternativa economica: **Sonnet 5.5 · medium**).
   > Troque o modelo/effort se quiser otimizar custo/qualidade.

2. **Onde registrar**:
   - Fluxo A (novo) → campo `💡 Sugestao de modelo` no topo do plano `A1.4` e por pedaco.
   - Fluxos B (legado) e C (manutencao) → topo da spec do pedaco ou em `STATUS.md`.

> **Nota**: nomes de modelo e valores de effort mudam com o tempo — atualize as tabelas acima quando
> o harness oferecer opcoes novas. Se o harness nao expor troca de modelo/effort, pule a sugestao.
> Sempre ofereca a alternativa economica junto da sugestao principal.

---

## PDD — Prompts como Artefatos

PDD (Prompt-Driven Development) governa a comunicacao com a IA: **prompts de geracao sao tratados
como artefatos versionados**, assim como specs e codigo. O prompt usado para gerar um pedaco fica
registrado junto ao pedaco, permitindo reproduzir e auditar a geracao.

### O que registrar

| Campo | Descricao |
|-------|-----------|
| Objetivo | O que o prompt deve gerar (1 frase) |
| Contexto | Artefatos de entrada (spec, glossario, pedacos anteriores) |
| Modelo + effort | O modelo e effort realmente usados (ver "Sugestao de Modelo e Effort") |
| Criterio de parada | Quando a geracao esta concluida (testes verdes, aprovacao) |

### Onde vive

- Local: `/prompts/[pedaco].md` (um arquivo por pedaco, junto ao dominio quando aplicavel).
- Tier: ✅ T4 obrigatorio · ⚡ T3 opcional · ❌ T0–T2.
- Versionado junto ao codigo (mesmo commit).

### Quando criar

No ciclo A2, **antes da ETAPA 2 (SPEC)**, registre o prompt do pedaco (template completo em
`references/templates-and-examples.md`).

> A sugestao de modelo/effort (secao anterior) define O QUE usar; o artefato PDD registra O QUE FOI
> usado, ligando prompt → modelo → effort → resultado.

---

## Checklists Rapidos

### Antes de Codar (aplicar conforme o tier)
- [ ] Glossario atualizado? (T3/T4)
- [ ] Spec criada e aprovada? (T2+)
- [ ] Cenarios BDD escritos e aprovados? (T3/T4)
- [ ] Estrutura de pastas segue DDD? (T3/T4)

### Antes de Entregar (aplicar conforme o tier)
- [ ] Suite completa passando? (T1+)
- [ ] Nenhum arquivo acima do limite do tipo? (T1+)
- [ ] CHANGELOG atualizado? (T2+)
- [ ] Zero magic strings? (T1+)
- [ ] Debito tecnico documentado com `// TODO`? (T2+)
- [ ] STATUS.md atualizado? (T2+)
- [ ] DEBITO_TECNICO.md atualizado? (T2+)
- [ ] IDEIAS.md revisado? (T2+)

### Ao Retomar Projeto
- [ ] Ler STATUS.md (e depois DEBITO_TECNICO.md + IDEIAS.md)
- [ ] Rodar todos os testes — algum quebrou?
- [ ] Identificar proximo pedaco da lista
- [ ] Verificar debito tecnico pendente

---

## Referencia: Padrao de Decomposicao

O padrao completo (Antes/Depois + exemplo real de monolito) esta em
`references/templates-and-examples.md`. A definicao operacional vive na Secao B, Fase 3.

Ordem de extracao: **Utils → Hooks → Componentes → Shell leve (~80-130 linhas) → Testes nos utils**.
