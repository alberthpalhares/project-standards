---
name: project-standards
description: >
  Use this skill whenever starting a NEW coding project, onboarding an EXISTING codebase,
  refactoring or restructuring code, or when the user mentions "boas praticas",
  "organizar projeto", "estruturar projeto", "padrao de projeto", "refatorar",
  "reestruturar", "projeto novo", "iniciar projeto", "scaffold", "arquitetura limpa",
  "clean architecture", "project setup", "project structure", or "code organization".
  Enforces DDD + SDD + BDD + TDD + PDD methodology for well-structured, auditable,
  token-efficient codebases. Covers both greenfield projects and legacy restructuring.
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

## Passo Zero: Entrevista de Descoberta (OBRIGATORIO)

Ao ativar esta skill, **ANTES de qualquer acao**, conduza uma entrevista rapida
com o usuario para classificar o projeto. Isso evita aplicar cerimonia demais em
coisas simples ou de menos em sistemas complexos.

### Como conduzir

Faca as 5 perguntas abaixo ao usuario. Use `ask_question` se disponivel, ou
pergunte diretamente no chat. Adapte a linguagem ao tom do usuario.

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

Combine as respostas usando a tabela de sinais. Em caso de conflito, use a **mediana**
dos sinais (nao a media — evita extremos).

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
| **T3** | Projeto Medio | SaaS com 3-5 modulos, app com auth e CRUD | SDD + BDD + TDD |
| **T4** | Sistema Complexo | ERP, multi-tenant, marketplace | DDD + SDD + BDD + TDD (tudo) |

### O que cada tier EXIGE e o que PULA

| Artefato / Pratica | T0 | T1 | T2 | T3 | T4 |
|--------------------|----|----|----|----|----| 
| Estrutura de pastas por dominio (DDD) | ❌ | ❌ | ❌ | ✅ | ✅ |
| GLOSSARIO.md | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Pasta /specs/ com especificacoes | ❌ | ❌ | ⚡ Inline | ✅ | ✅ |
| Cenarios BDD (DADO/QUANDO/ENTAO) | ❌ | ❌ | ❌ | ✅ UI | ✅ |
| TDD (RED → GREEN → REFACTOR) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Limite de linhas por arquivo | ❌ | ⚡ 200 | ✅ 150/200 | ✅ 150/200 | ✅ 150/200 |
| CHANGELOG.md | ❌ | ❌ | ⚡ | ✅ | ✅ |
| Decomposicao de monolitos | ❌ | ❌ | ⚡ Se >200 | ✅ | ✅ |
| Aprovacao humana entre etapas | ❌ | ❌ | ⚡ | ✅ Spec+BDD | ✅ Cada |

**Legenda**: ✅ Obrigatorio | ⚡ Adaptado/Opcional | ❌ Pular

> **Regra**: na duvida entre dois tiers, escolha o MENOR. Subir depois e facil.

---

## Deteccao de Cenario

Apos confirmar o tier com o usuario, identifique o cenario:

| Sinal | Cenario | Acao |
|-------|---------|------|
| Pasta vazia ou `npx create-*` | **NOVO PROJETO** | Ir para Secao A |
| Codigo existente, sem padrao claro | **PROJETO LEGADO** | Ir para Secao B |
| Projeto ja organizado, nova feature | **MANUTENCAO** | Ir para Secao C |
| Tier T0 (nao-codigo) | **DOCUMENTO/RELATORIO** | Ir para Secao D |

> **Importante**: as Secoes A, B e C descrevem o fluxo COMPLETO (T4).
> Para tiers menores, **pule as etapas marcadas como ❌ na tabela acima**.
> Exemplo: projeto T1 → va direto para setup de testes + TDD, sem glossario nem specs.

---

## Secao A: Projeto Novo (Greenfield)

### A1. Fundacao (antes de qualquer codigo)

Execute estes passos na ordem. **NAO pule etapas. NAO gere codigo de producao antes do passo A4.**

#### Passo A1.1 — Glossario (DDD)
Crie `GLOSSARIO.md` na raiz do projeto com os termos de negocio:

```markdown
# Glossario — Linguagem Ubiqua

| Termo | Definicao | Contexto |
|-------|-----------|----------|
| [termo] | [definicao clara] | [modulo onde se aplica] |
```

**Regra**: todo nome de variavel, funcao, tabela e rota DEVE usar os termos deste arquivo.
Se surgir um termo novo, atualize o glossario ANTES de usar no codigo.

#### Passo A1.2 — Estrutura de Pastas (DDD)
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
- Arquivos compartilhados vivem em `lib/` ou `shared/`
- Constantes globais em `lib/constants.js` (nunca magic strings)
- Utilitarios puros (sem side effects) em `lib/utils/`

#### Passo A1.3 — Configuracao de Testes
- Configure o framework de testes adequado a stack (Vitest, Jest, Pytest, etc.)
- Crie um teste trivial (`1 + 1 = 2`) para validar o setup
- Rode e confirme que passa

#### Passo A1.4 — Plano de Implementacao
Divida o projeto em pedacos pequenos, ordenados por dependencia:

```markdown
# Plano de Implementacao

## Pedaco 1: [nome]
- Dependencias: nenhuma
- Cenarios de teste: [lista]

## Pedaco 2: [nome]
- Dependencias: Pedaco 1
- Cenarios de teste: [lista]
```

**Apresente tudo ao usuario para aprovacao antes de prosseguir.**

---

### A2. Ciclo de Implementacao (para cada pedaco)

Para CADA pedaco aprovado, siga o fluxo completo:

```
ETAPA 1 — GLOSSARIO: Termos novos? Atualize GLOSSARIO.md
ETAPA 2 — SPEC: Crie /specs/[nome].md
           → Objetivo, Inputs, Outputs, Regras, Erros, Criterios de Aceite
           [PARE — aguarde aprovacao]
ETAPA 3 — BDD: Cenarios DADO/QUANDO/ENTAO baseados na spec
           [PARE — aguarde aprovacao]
ETAPA 4 — TDD RED: Testes automatizados dos cenarios. Rode — devem FALHAR
ETAPA 5 — TDD GREEN: Codigo MINIMO para passar
ETAPA 6 — TDD REFACTOR: Limpe o codigo. Rode todos os testes
ETAPA 7 — VERIFY: Suite COMPLETA. Mostre resultado
```

> **Regra de ouro**: NAO avance para a proxima etapa sem completar a atual.

---

## Secao B: Projeto Existente (Legado / Reestruturacao)

### B1. Auditoria (Fase 1 — Analise)

**NAO altere codigo nesta fase.** Apenas analise e documente.

#### Passo B1.1 — Inventario
Levante e documente:

| Item | Como verificar |
|------|----------------|
| Arquivos > 200 linhas | Listar todos — sao candidatos a refatoracao |
| Funcoes > 30 linhas | Candidatas a extracao |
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

### B2. Reestruturacao (Fases 2-4)

Execute em fases sequenciais, validando cada uma:

#### Fase 2 — Core e Configuracao
- Crie `GLOSSARIO.md` com termos do dominio
- Crie `lib/constants.js` para rotas e chaves globais
- Configure framework de testes (se ausente)
- Crie helpers/wrappers compartilhados

#### Fase 3 — Migracao por Dominio (um modulo por vez)
Para cada modulo, aplique o **Padrao de Decomposicao**:

```
ARQUIVO MONOLITO (>150 linhas)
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
        └── Manter: Shell orquestrador (~50-130 linhas)
              (importa hooks e componentes, compoe a tela)
```

**Limites inegociaveis**:

| Tipo de arquivo | Limite maximo |
|-----------------|---------------|
| Componente de View (React/Vue/etc) | 150 linhas |
| Hook / Composable | 150 linhas |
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
- Debito tecnico documentado com `// TODO`

---

## Secao C: Manutencao (Nova Feature em Projeto Organizado)

Siga o ciclo da Secao A2 (ETAPAS 1-7) para cada nova funcionalidade.

Adicionalmente, antes de editar QUALQUER arquivo:

| Verificacao | Acao |
|-------------|------|
| Quem importa este arquivo? | Checar dependentes |
| Quais testes cobrem isso? | Rodar antes de editar |
| Vai ultrapassar 150 linhas? | Planejar decomposicao |
| Tem spec? | Atualizar spec PRIMEIRO se requisito mudou |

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
| Codigo sem spec | PARE. Crie a spec primeiro |
| Arquivo > 150 linhas (view) | Decomponha antes de continuar |
| Magic strings | Mova para constants |
| `alert()` / `confirm()` | Use sistema de toasts/modais |
| Logica de negocio em componente UI | Extraia para hook ou utils |
| Duplicacao de logica | Extraia para funcao compartilhada |
| Import circular | Reestruture dependencias |
| Spec desatualizada | Atualize spec ANTES do codigo |

### Rastreabilidade

Apos QUALQUER modificacao de codigo:

1. **CHANGELOG.md** — registrar o que mudou, quando e onde
2. **Testes** — suite completa passando
3. **Specs** — atualizadas se requisitos mudaram
4. **Glossario** — atualizado se termos novos surgiram

### Economia de Tokens

A arquitetura DEVE ser desenhada para que a IA localize arquivos exatos
instantaneamente. Isso significa:

- **Isolamento**: cada modulo contem tudo que precisa
- **Nomes descritivos**: nome do arquivo = responsabilidade
- **Arquivos pequenos**: ler 80 linhas e NOT 800
- **Constantes centralizadas**: uma fonte de verdade para rotas, chaves, configs
- **Colocation**: teste proximo do codigo que testa

---

## Checklists Rapidos

### Antes de Codar
- [ ] Glossario atualizado?
- [ ] Spec criada e aprovada?
- [ ] Cenarios BDD escritos e aprovados?
- [ ] Estrutura de pastas segue DDD?

### Antes de Entregar
- [ ] Suite completa passando?
- [ ] Nenhum arquivo > 150 linhas (view)?
- [ ] CHANGELOG atualizado?
- [ ] Zero magic strings?
- [ ] Debito tecnico documentado com `// TODO`?

### Ao Retomar Projeto
- [ ] Rodar todos os testes — algum quebrou?
- [ ] Ler CHANGELOG / PROGRESS.md
- [ ] Identificar proximo pedaco da lista
- [ ] Verificar debito tecnico pendente

---

## Fluxo Visual Completo

```
┌─────────────────────────────────────────────────────┐
│  ENTREVISTA DE DESCOBERTA (5 perguntas)             │
│  → Classifica o tier: T0 / T1 / T2 / T3 / T4       │
│  → Usuario confirma                                 │
├───────────┬───────────┬─────────────┬───────────────┤
│  T0       │  T1       │  T2 / T3    │  T4           │
│  Doc/     │  Script   │  Projeto    │  Sistema      │
│  Report   │  simples  │  medio      │  complexo     │
│  ↓        │  ↓        │  ↓          │  ↓            │
│  Secao D  │  Setup +  │  Spec leve  │  Fluxo        │
│  (sem     │  TDD      │  + TDD      │  completo     │
│  codigo)  │  direto   │  (+ BDD T3) │  DDD+SDD+     │
│           │           │             │  BDD+TDD      │
├───────────┴───────────┴─────────────┴───────────────┤
│  CENARIO: Novo (A) / Legado (B) / Manutencao (C)   │
│  → Aplica APENAS as etapas do tier classificado     │
└─────────────────────────────────────────────────────┘
```

---

## Referencia: Padrao de Decomposicao (baseado em 65 refatoracoes reais)

A experiencia de decompor 65+ monolitos no ERP produziu este padrao replicavel:

### Antes (monolito tipico)
```
ComponenteX.jsx (800 linhas)
  - estado local useState x15
  - fetch de dados
  - logica de calculos
  - handlers de submit
  - UI complexa com 5 secoes
```

### Depois (arquitetura limpa)
```
ComponenteX/
  ├── ComponenteX.jsx          (~80 linhas — shell orquestrador)
  ├── hooks/
  │   ├── useComponenteX.js    (~100 linhas — estado e side effects)
  │   ├── useSubFeature1.js    (hook especializado se necessario)
  │   └── useSubFeature2.js
  ├── components/
  │   ├── SectionA.jsx         (~60 linhas — UI pura)
  │   ├── SectionB.jsx
  │   └── SectionC.jsx
  ├── utils/
  │   ├── componenteXUtils.js  (~80 linhas — logica pura, sem side effects)
  │   └── __tests__/
  │       └── componenteXUtils.test.js
  └── index.js                 (re-export opcional)
```

### Regras da decomposicao
1. **Utils primeiro**: extraia calculos e formatacoes puros (testavel isoladamente)
2. **Hooks depois**: extraia estado e side effects (depende dos utils)
3. **Componentes por ultimo**: quebre a UI em secoes visuais coesas
4. **Shell leve**: o componente principal vira orquestrador de ~80-130 linhas
5. **Testes nos utils**: foque testes unitarios na logica pura (rapidos e baratos)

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
