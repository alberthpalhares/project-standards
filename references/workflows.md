# Referencia: Fluxos A / B / C / D Passo a Passo

> Carregue a secao do cenario detectado **antes do primeiro arquivo** daquele cenario.
> As secoes descrevem o fluxo COMPLETO (T4). Em tiers menores, pule o que a matriz
> EXIGE/PULA da SKILL.md marca como ❌.

---

## Secao A: Projeto Novo (Greenfield)

### A1. Fundacao (nada de codigo de producao antes de A1.5)

#### A1.1 — Arquivo de regras
Crie `AGENTS.md` curto + apontadores para as outras IDEs, com o tier gravado e a tabela
Regra → Trava (vazia no comeco: cada regra ganha a trava quando a trava existir).
Template em `references/agents-md-template.md`. Em T1, um `AGENTS.md` de 10 linhas basta.

#### A1.2 — Glossario (Linguagem Ubiqua) — T3 ⚡ · T4 ✅
`GLOSSARIO.md` na raiz, 4 colunas (template em `references/templates-and-examples.md`):
- `Termo no Codigo` = identificador usado no codigo (ingles, na convencao da linguagem).
- Todo nome de variavel, funcao, tabela e rota usa o `Termo no Codigo` correspondente.
- A coluna `Contexto` define a fronteira do modulo (1 contexto = 1 pasta de dominio).
- Termo novo entra no glossario ANTES de aparecer no codigo.

#### A1.3 — Context Map + Estrutura de Pastas (DDD pragmatico) — T3/T4
Liste os contextos limitados (coluna `Contexto` do glossario):

| Contexto | Responsabilidade | Depende de |
|----------|------------------|------------|
| Vendas | pedidos, faturas | Contatos |
| Contatos | clientes | — |

Organize por **dominio de negocio**, nunca por tipo tecnico (`controllers/`, `models/`):
- Cada dominio contem tudo que precisa (componentes, hooks, servidor, schemas, utils, testes).
- `shared/` so para o que 2+ dominios usam.
- Um dominio vira subdominio quando uma parte tem fronteira e regras proprias.
- Constantes (rotas, chaves, config) no modulo compartilhado, na linguagem do projeto;
  um literal vira constante quando aparece em 2+ arquivos ou e rota/chave/config.
- **Convencao do framework vence a da skill** (nome de arquivo, local de pasta).

**Next.js (App Router, TypeScript)** — arquivos em kebab-case, como o proprio Next e o shadcn/ui geram:
```
src/
  app/                       # so rotas: page.tsx/layout.tsx finos que chamam o modulo
    (app)/contatos/page.tsx
  modules/
    <dominio>/
      components/            # contact-form.tsx, contact-list.tsx
      hooks/                 # use-contacts.ts
      server/                # server actions, consultas
      schemas/               # validacao (Zod etc.)
      utils/                 # logica pura
      __tests__/
  shared/
    ui/                      # pecas geradas (ex.: shadcn) — intocadas
    components/              # wrappers e componentes nossos compartilhados
    constants.ts             # rotas, chaves, enums
  server/                    # clientes de banco, auth, guards
```

**Python (FastAPI / Django)** — snake_case:
```
src/<dominio>/{router.py, service.py, repository.py, schemas.py, models.py, tests/}
src/core/{config.py, database.py, constants.py}
```

**Node.js (Express / Fastify)**:
```
src/modules/<dominio>/{controller, service, repository, validator, routes, __tests__/}
src/shared/{middleware/, utils/, constants}
```

#### A1.4 — Testes e porta de verificacao
- Configure o framework de testes da stack; crie um teste trivial e rode.
- Crie a **porta de verificacao unica** (`verify.sh`, `make verify`, `just verify`, task do
  CI): typecheck + lint + testes + build + travas. Uma porta, um codigo de saida.
- **Proveta da porta**: faca um teste falhar de proposito e confirme que a porta sai
  diferente de zero. Detalhe em `references/governance.md`.

#### A1.5 — Plano de implementacao
Divida em pedacos pequenos, ordenados por dependencia. O plano **mora no repositorio**
(`PLANO.md` ou `docs/plano.md`), nunca so na pasta da ferramenta de IA.

```markdown
# Plano de Implementacao
> Sugestao de modelo (planejamento): [Modelo · effort]

## Pedaco 1: [nome]
- Dependencias: nenhuma
- Cenarios de teste: [lista]
- Modelo sugerido (execucao): [Modelo · effort]
```

Em T3/T4, agrupe pedacos em **fases**; cada fase abre com o portao de entrada e fecha com a
auditoria (`references/governance.md`). **Apresente tudo para aprovacao antes de codar.**

### A2. Ciclo de Implementacao — detalhe das etapas

| Etapa | O que fazer | Saida |
|-------|-------------|-------|
| 0.5 PDD | Anunciar modelo/effort; registrar o usado no STATUS ao final | Linha no STATUS |
| 1 Glossario | Termo novo? Atualizar antes do codigo | GLOSSARIO.md |
| 2 Spec | Template enriquecido; em T3/T4 com "O que esta fase herda" | `/specs/<nome>.md` ⏸ |
| 3 BDD | Cenarios DADO/QUANDO/ENTAO na secao propria da spec (ou `.bdd.md`) | Cenarios com ID ⏸ |
| 4 RED | Um teste por cenario (mesmo ID). Rodar: tem que FALHAR pelo motivo certo | Testes vermelhos |
| 5 GREEN | Codigo minimo para passar | Testes verdes |
| 6 REFACTOR | Limpar; alerta de tamanho; rodar tudo | Suite verde |
| 7 VERIFY | Rodar a porta; listar o que ela NAO cobre e como foi conferido | Saida da porta |
| 8 Continuidade | STATUS, adiados com destino, IDEIAS, CHANGELOG, aprendizados | Docs em dia |

"Falhar pelo motivo certo": o vermelho tem que vir da funcionalidade ausente, nao de import
quebrado, erro de sintaxe ou banco fora do ar. Leia a mensagem.

---

## Secao B: Projeto Existente (Legado / Reestruturacao)

### B1. Auditoria (nao altere codigo nesta fase)

| Item | Como verificar |
|------|----------------|
| Arquivos acima do alvo do tipo | Listar por faixa (aviso/atencao/alto/critico) |
| Funcoes > 20 linhas, > 3 args, > 2 niveis | Candidatas a extracao |
| Duplicacao de logica e dois padroes para a mesma coisa | Erro, validacao, tipo de resultado |
| Magic strings/numbers | Literais repetidos, rotas e chaves soltas |
| Acoplamento circular | Mapear imports cruzados |
| Testes existentes | Quantidade, cobertura, assertivas frouxas |
| Stack declarada x dependencias | README/docs citam lib que nao esta no manifesto? |
| Regras escritas sem trava | Cada regra do README/AGENTS aponta para o que a cobra? |
| Documentacao | CHANGELOG, README, specs — o codigo sustenta? |

Diagnostico para o usuario:
```markdown
# Diagnostico do Projeto
## Saude Geral
- Arquivos: X · acima do alvo: Y (por faixa) · cobertura: Z% · docs: [status]
## Problemas Criticos
1. [problema] — [impacto] — [arquivo(s)]
## Adiados (cada um com destino: → Fase N / → sem fase + motivo)
## Proposta de Nova Estrutura
[arvore de pastas por dominio]
```
**Aguarde aprovacao antes de prosseguir.**

### B2. Reestruturacao

**Fase 2 — Core e configuracao**: `AGENTS.md` + apontadores (tier gravado), `GLOSSARIO.md`,
modulo de constantes, framework de testes, porta de verificacao com proveta, `STATUS.md`,
`IDEIAS.md`, `CHANGELOG.md` e o destino dos adiados (T2+).

**Fase 3 — Migracao por dominio (um modulo por vez)**, padrao de decomposicao:
```
ARQUIVO MONOLITO (acima do alvo do tipo)
  ├── Extrair logica pura     → utils/      (calculos, formatacao, validacoes)
  ├── Extrair estado/efeitos  → hooks/      (fetch, submit, estado)
  ├── Extrair secoes de UI    → components/ (cada secao vira componente)
  └── Manter shell orquestrador (~80-130 linhas): importa e compoe
```
Exemplo completo (antes/depois) em `references/templates-and-examples.md`.

Protocolo TDD de refatoracao:
1. Testes existentes passando (baseline). Sem teste? Escreva testes de caracterizacao antes.
2. Extraia utils → rode. 3. Extraia hooks → rode. 4. Extraia componentes → rode.
5. Suite completa e porta verdes — zero regressao.

**Fase 4 — Validacao e documentacao**: porta verde; CHANGELOG, GLOSSARIO, specs, STATUS e
IDEIAS atualizados; todo adiado com destino grepavel; tabela Regra → Trava preenchida.

---

## Secao C: Manutencao (nova feature em projeto organizado)

Siga o ciclo A2 para cada funcionalidade. Antes de editar QUALQUER arquivo:

| Verificacao | Acao |
|-------------|------|
| Quem importa este arquivo? | Checar dependentes |
| Quais testes cobrem isso? | Rodar antes de editar |
| Vai passar do alvo do tipo? | Planejar a decomposicao junto |
| Tem spec? | Atualizar a spec PRIMEIRO se o requisito mudou |
| E a primeira spec de uma fase nova? (T3/T4) | Portao de entrada antes (governance.md) |
| E a ultima entrega da fase? (T3/T4) | Auditoria de fim de fase depois (governance.md) |

---

## Secao D: Documento / Relatorio (Tier T0)

**D1. Antes de escrever**: objetivo em UMA frase; audiencia (tecnica, executiva, mista);
secoes principais com os topicos de cada uma.

**D2. Boas praticas**:

| Pratica | Como aplicar |
|---------|-------------|
| Clareza | Uma ideia por paragrafo. Frases curtas |
| Evidencias | Dados e referencias, nao opinioes |
| Escaneabilidade | Titulos, tabelas, listas |
| Acionabilidade | Cada secao termina com proximo passo ou conclusao |
| Versionamento | Documento que evolui leva data e versao no cabecalho |

**D3. Quando o documento vira codigo** (scripts de processamento, automacao de geracao,
queries, pipelines): reclassifique para T1 ou T2, grave o tier novo e siga a Secao A.
