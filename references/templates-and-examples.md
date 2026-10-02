# Referencia: Templates e Exemplos

## Template de Spec (SDD)

```markdown
# Spec: [Nome da Funcionalidade]

## Objetivo
[Uma frase que descreve o que esta feature faz]

## Inputs (Entradas)
| Campo | Tipo | Obrigatorio | Validacao |
|-------|------|-------------|-----------|
| [campo] | [tipo] | Sim/Nao | [regras] |

## Outputs (Saidas)
| Caso | Resultado |
|------|-----------|
| Sucesso | [o que retorna/exibe] |
| Erro | [o que retorna/exibe] |

## Regras de Negocio
1. [regra 1]
2. [regra 2]

## Casos de Erro
| Erro | Condicao | Mensagem |
|------|----------|----------|
| [nome] | [quando ocorre] | [mensagem exibida] |

## Criterios de Aceite
- [ ] [condicao verificavel 1]
- [ ] [condicao verificavel 2]
```

---

## Template de Cenarios BDD

```markdown
# Cenarios: [Nome da Funcionalidade]

## Cenario 1: Caminho feliz
DADO que [situacao inicial]
E [pre-condicao adicional]
QUANDO [acao do usuario]
ENTAO [resultado esperado]
E [resultado adicional]

## Cenario 2: Erro de validacao
DADO que [situacao inicial]
QUANDO [acao com dados invalidos]
ENTAO [mensagem de erro exibida]
E [sistema permanece no estado anterior]

## Cenario 3: Caso de borda
DADO que [situacao limite]
QUANDO [acao do usuario]
ENTAO [comportamento esperado no limite]
```

---

## Template de GLOSSARIO.md

```markdown
# Glossario — Linguagem Ubiqua

> Todos os termos de negocio usados neste projeto.
> Codigo, documentacao e interface DEVEM usar estes termos.

| Termo | Definicao | Contexto | Termo no Codigo |
|-------|-----------|----------|-----------------|
| Pedido | Solicitacao formal de compra | Modulo Vendas | `order` |
| Cliente | Pessoa ou empresa compradora | Modulo Contatos | `customer` |
| Fatura | Documento de cobranca | Modulo Financeiro | `invoice` |
```

---

## Template de STATUS.md

```markdown
# STATUS — Estado Atual do Projeto

> Leia este arquivo ANTES de qualquer acao para saber onde retomar.
> Atualize ao final de cada sessao de trabalho.
> Limite: ~100 linhas. Se passar, mova o "Concluido" antigo para CHANGELOG.md.

## Visao Geral
- Projeto: [nome]
- Tier: T[X]
- Ultima atualizacao: [data]
- Status: [em andamento / pausado / concluido]

## Concluido
- [x] [pedaco/tarefa] — [data]

## Em andamento
- [~] [pedaco/tarefa] — [progresso]

## Falta fazer (proximos passos)
- [ ] [pedaco/tarefa] — [dependencias]

## Onde retomar
[1-2 frases: arquivo/pedaco exato + primeiro passo concreto]
```

---

## Template de DEBITO_TECNICO.md

```markdown
# Debito Tecnico

> Coisas que nao foram possiveis de implementar/executar agora.
> Revise antes de comecar features relacionadas.
> Limite: ~50 linhas. Item resolvido = REMOVA a linha (a resolucao vai para CHANGELOG.md).

| ID | Item | Motivo | Impacto | Prioridade | Quando rever |
|----|------|--------|---------|------------|--------------|
| DT-01 | [o que ficou pendente] | [por que nao foi feito] | [o que quebra/custa] | Alta/Media/Baixa | [gatilho ou data] |
```

---

## Template de IDEIAS.md

```markdown
# Ideias

> Ideias surgidas durante o desenvolvimento.
> NAO implementar imediatamente: analisar e estimar antes.
> Limite: ~50 linhas. Ideia aprovada vira pedaco no plano; descartada = REMOVA.

| ID | Ideia | Contexto | Analise (custo x beneficio) | Previsao de implementacao | Status |
|----|-------|----------|-----------------------------|---------------------------|--------|
| ID-01 | [ideia] | [quando/por que surgiu] | [impacto esperado] | [curto/medio/longo prazo ou 'descartar'] | [nova / em analise / aprovada / descartada] |
```

---

## Template de Prompt PDD

```markdown
# Prompt: [Nome do Pedaco]

> Prompt de geracao versionado junto ao pedaco (PDD).

## Objetivo
[o que este prompt deve gerar, em 1 frase]

## Contexto (artefatos de entrada)
- Spec: /specs/[nome].md
- Glossario: [termos relevantes]
- Pedacos anteriores: [dependencias]

## Modelo + effort usados
- Modelo: [ex.: Claude Opus 5.5]
- Effort: [ex.: high]

## Criterio de parada
- [ex.: testes verdes em __tests__ e aprovacao humana]
```

---

## Template de CHANGELOG.md

```markdown
# Changelog

> Ordem reversa (mais recente no topo). Arquive entradas > 6 meses em CHANGELOG-YYYY.md.

## [Unreleased]
### Adicionado
### Alterado
### Corrigido

## [0.1.0] — [data]
- [mudanca resumida] ([ref])
```

---

## Exemplo Real: Decomposicao de Monolito

### Antes: `FinanceiroPage.js` (900 linhas)

```javascript
// ❌ Monolito: useState x15, useEffect x10, handlers x15, 500 linhas de JSX, logica contabil inline
```

### Depois: Arquitetura Limpa

```
app/financeiro/
  ├── page.js                     (~70 linhas — shell)
  ├── hooks/
  │   └── useFinance.js           (~120 linhas — orquestracao)
  ├── utils/
  │   ├── dreUtils.js             (~80 linhas — calculos puros)
  │   └── __tests__/
  │       └── dreUtils.test.js    (12 testes)
  └── components/
      ├── FinanceHeader.jsx       (~40 linhas)
      ├── FinanceTabs.jsx         (~30 linhas)
      ├── FinanceOverview.jsx     (~60 linhas)
      ├── FinanceTransactions.jsx (~80 linhas)
      ├── FinanceDre.jsx          (~90 linhas)
      └── FinanceAccounts.jsx     (~50 linhas)
```

```javascript
// ✅ Shell limpo — page.js
import { useFinance } from './hooks/useFinance';
import { FinanceHeader } from './components/FinanceHeader';
import { FinanceTabs } from './components/FinanceTabs';
// ...

export default function FinanceiroPage() {
  const finance = useFinance();

  return (
    <div>
      <FinanceHeader {...finance.headerProps} />
      <FinanceTabs
        tab={finance.tab}
        onTabChange={finance.setTab}
        content={finance.tabContent}
      />
    </div>
  );
}
```

```javascript
// ✅ Utils puro — dreUtils.js
export function calculateGrossProfit(revenue, costs) {
  return revenue - costs;
}
```

```javascript
// ✅ Teste unitario — dreUtils.test.js
it('receita menos custos', () => {
  expect(calculateGrossProfit(10000, 3000)).toBe(7000);
});
```

---

## Exemplo: Estrutura de Pastas por Stack

### Next.js (App Router)

```
src/
  app/
    [modulo]/
      page.js
      hooks/
      components/
      utils/
        __tests__/
  components/          # compartilhados
    [componente]/
      [Componente].jsx
      hooks/
      components/
      utils/
        __tests__/
  lib/
    constants.js       # rotas, chaves, enums
    utils/             # helpers genericos
    supabase.js        # client DB
```

### Python (FastAPI / Django)

```
src/
  [dominio]/
    router.py          # endpoints
    service.py         # logica de negocio
    repository.py      # acesso a dados
    schemas.py         # validacao de entrada/saida
    models.py          # entidades do dominio
    tests/
      test_service.py
      test_router.py
  core/
    config.py
    database.py
    constants.py
```

### Node.js (Express / Fastify)

```
src/
  modules/
    [dominio]/
      controller.js
      service.js
      repository.js
      validator.js
      routes.js
      __tests__/
  shared/
    middleware/
    utils/
    constants.js
```
