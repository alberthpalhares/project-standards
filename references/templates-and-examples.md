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

## Exemplo Real: Decomposicao de Monolito

### Antes: `FinanceiroPage.js` (900 linhas)

```javascript
// ❌ Monolito — tudo junto
export default function FinanceiroPage() {
  const [transactions, setTransactions] = useState([]);
  const [accounts, setAccounts] = useState([]);
  const [period, setPeriod] = useState('month');
  const [tab, setTab] = useState('overview');
  // ... +30 useStates
  // ... +10 useEffects
  // ... +15 handlers
  // ... 500 linhas de JSX

  const calculateDRE = (items) => {
    // 80 linhas de logica contabil
  };

  return (
    <div>
      {/* 400 linhas de UI com condicoes aninhadas */}
    </div>
  );
}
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

export function calculateEBITDA(grossProfit, operatingExpenses) {
  return grossProfit - operatingExpenses;
}

export function calculateNetProfit(ebitda, taxes, depreciation) {
  return ebitda - taxes - depreciation;
}
```

```javascript
// ✅ Teste unitario — dreUtils.test.js
import { describe, it, expect } from 'vitest';
import { calculateGrossProfit, calculateEBITDA } from '../dreUtils';

describe('dreUtils', () => {
  describe('calculateGrossProfit', () => {
    it('deve retornar receita menos custos', () => {
      expect(calculateGrossProfit(10000, 3000)).toBe(7000);
    });

    it('deve retornar negativo quando custos excedem receita', () => {
      expect(calculateGrossProfit(1000, 5000)).toBe(-4000);
    });

    it('deve lidar com valores zero', () => {
      expect(calculateGrossProfit(0, 0)).toBe(0);
    });
  });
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
