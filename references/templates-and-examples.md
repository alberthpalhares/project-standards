# Referencia: Templates e Exemplos

> Carregue este arquivo ao criar spec, cenarios BDD, GLOSSARIO, STATUS, DEBITO_TECNICO,
> IDEIAS, APRENDIZADOS, CHANGELOG ou prompt PDD, ou ao decompor um monolito.
> Template do AGENTS.md: `references/agents-md-template.md`.
> Estrutura de pastas por stack: `references/workflows.md` (A1.3).

---

## Template de Spec (SDD) — com BDD embutido

Secoes marcadas (T3/T4) podem ser omitidas em T2. Spec inline (T2) = Objetivo + Regras +
Criterios de aceite no topo do arquivo ou no PR.

```markdown
# Spec — [Nome da funcionalidade]

- **Fase:** [N] · **Dominio/modulo:** [nome] · **Status:** rascunho | aguardando aprovacao | aprovada | implementada
- **Termos novos no GLOSSARIO.md:** [sim/nao — se sim, adicionar antes]
- **Modelo sugerido:** [Modelo · effort]

## 1. Objetivo
Uma frase, sem jargao: o que muda na vida de quem usa quando isto existir.

## 2. O que esta fase herda (T3/T4 — portao de entrada)
Resultado da varredura de specs anteriores, IDEIAS e debito por "→ Fase N": cada item e o
que ele exige daqui. Spec sem esta secao nao vai para aprovacao.

## 3. Entradas
| Campo | Tipo | Obrigatorio | Validacao |
|-------|------|-------------|-----------|

## 4. Saidas
O que quem usa ve, o que e gravado, o que e disparado (e-mail, notificacao, evento).

## 5. Regras de negocio
1. Regra numerada, sem ambiguidade. Calculo por extenso, com exemplo numerico.

## 6. Erros e casos-limite
| Situacao | Comportamento esperado | Mensagem ao usuario |
|----------|------------------------|---------------------|

## 7. Seguranca (quando houver dado de usuario/inquilino)
Quem pode o que; de onde vem a identidade; acesso publico? (padrao: nao).

## 8. Cenarios BDD
CENARIO B1: [caminho feliz]
DADO   [contexto]
QUANDO [acao]
ENTAO  [resultado observavel]

CENARIO B2: [erro de validacao]
CENARIO B3: [caso de borda]
(Multi-inquilino: sempre um cenario de acesso cruzado.)
Cada cenario gera >= 1 teste com o mesmo ID (B1, B2...).

## 9. O que o humano confere na tela
- [ ] Abrir [endereco], clicar em [X], ver [Y]. Conferir que [Z] NAO aparece.

## 10. Criterios de aceite
- [ ] Condicao verificavel 1 (teste B1 verde)
- [ ] Porta de verificacao verde; o que ela nao cobre foi conferido: [e2e, ...]

## 11. Fora de escopo → destino
| O que nao entra | Alocacao |
|-----------------|----------|
| [item] | → Fase N — [motivo] / → sem fase — [motivo] |

## 12. Limites conhecidos (T3/T4)
O que esta entrega faz de forma incompleta de proposito, com destino no mesmo formato.

## 13. Travas que esta spec deixa (T3/T4)
Teste ou conformidade que esta spec cria/estende para cobrar o padrao dela no codigo futuro.

## 14. Correcoes (preenchida durante a implementacao)
- [data] — [o que mudou em relacao ao texto aprovado] — [motivo]
```

### BDD em arquivo separado (opcional)

Se o projeto preferir, os cenarios vao para `/specs/[nome].bdd.md` com os mesmos IDs, e a
secao 8 da spec so aponta para ele. Spec = CONTRATO (entradas/saidas/regras/erros);
BDD = EXEMPLOS concretos que instanciam o contrato.

---

## Template de GLOSSARIO.md

```markdown
# Glossario — Linguagem Ubiqua
> Codigo, documentacao e interface usam estes termos. Termo novo entra aqui ANTES do codigo.

| Termo | Definicao | Contexto | Termo no Codigo |
|-------|-----------|----------|-----------------|
| Pedido | Solicitacao formal de compra | Vendas | `order` |
| Cliente | Pessoa ou empresa compradora | Contatos | `customer` |
```

---

## Template de STATUS.md

```markdown
# STATUS — Estado Atual do Projeto
> Leia ANTES de qualquer acao. Atualize ao fim de TODA sessao, mesmo interrompida.
> Retrato, nao diario: ~100 linhas. "Concluido" antigo vai para o CHANGELOG.md.

## Visao Geral
- Projeto: [nome] · Tier: T[X] · Fase atual: [N — nome] · Ultima atualizacao: [data, IDE]

## Concluido (ultimo marco)
- [x] [pedaco] — [data] — modelo usado: [Modelo · effort]

## Em andamento
- [~] [pedaco] — [progresso; o que ficou pela metade]

## Aguardando aprovacao
- ⏸ [o que, e o que o dono deve testar na tela]

## Onde retomar
[1-2 frases: arquivo/pedaco exato + primeiro passo concreto]

## Fora da porta de verificacao
[o que precisa ser conferido a mao e ainda nao foi: e2e, migration hospedada...]
```

---

## Template de DEBITO_TECNICO.md (padrao em T2; opcional em T3/T4)

```markdown
# Debito Tecnico
> Todo item tem destino grepavel. Resolvido = REMOVA a linha (resolucao vai para o CHANGELOG).

| ID | Item | Motivo | Custo de adiar | Alocacao |
|----|------|--------|----------------|----------|
| DT-01 | [pendencia] | [por que nao agora] | [o que fica caro] | → Fase 3 — [motivo] |
| DT-02 | [pendencia] | [...] | [...] | → sem fase — [o que faria entrar] |
```

---

## Template de IDEIAS.md

```markdown
# Ideias
> Nada aqui esta aprovado. Ideia so entra com triagem (4 campos). ~15 linhas por entrada.
> Sai daqui quando vira spec (implementada) ou e descartada.

## [Nome da ideia]
- **Levantada:** [data, por quem]
- **O que o plano/specs ja dizem:** [nada | duplica X | conflita com spec Y em Z]
- **Alocacao:** → Fase N — [motivo]  (ou → sem fase — [motivo])
- **Custo de adiar:** [o que fica caro se esperar]
- **Muda escopo de fase?** [nao | sim → aguardando aprovacao]
[2-6 linhas de descricao]
```

---

## Template de APRENDIZADOS.md (opcional; pode ficar fora do Git)

```markdown
# Aprendizados — como ja tropecamos
> Ler no inicio da sessao. Escrever quando algo custou tempo. Reler na auditoria de fase.

## [data] — [titulo curto do tropeco] (Fase N)
- **Sintoma:** o que se via.
- **Causa raiz:** o que era de verdade.
- **Conserto:** o que foi feito (commit/arquivo).
- **Como evitar:** a regra ou trava que impede de novo (ou "candidata a trava").

## Padroes recorrentes
| Padrao | Ocorrencias | Virou trava? |
|--------|-------------|--------------|
```

---

## Template de Prompt PDD (so se o projeto quiser `/prompts/`)

```markdown
# Prompt: [Nome do Pedaco]
## Objetivo — [o que deve gerar, em 1 frase]
## Contexto — Spec: /specs/[nome].md · Glossario: [termos] · Pedacos anteriores: [deps]
## Modelo + effort usados — [ex.: Claude Opus 5.5 · high]
## Criterio de parada — [ex.: testes do pedaco verdes e aprovacao humana]
```

---

## Template de CHANGELOG.md

```markdown
# Changelog
> Ordem reversa. Uma linha por mudanca relevante. Arquive > 6 meses em CHANGELOG-YYYY.md.

## [Unreleased]
- [data] [mudanca resumida] ([spec/PR])
```

---

## Exemplo Real: Decomposicao de Monolito

Antes: `financeiro/page.tsx` com 900 linhas — 15 estados, 10 efeitos, 15 handlers, 500 linhas
de JSX e logica contabil inline (alerta **critico**: 600% do alvo de 150).

Depois (Next.js, kebab-case — a convencao do framework vence a da skill):
```
src/app/(app)/financeiro/page.tsx       (~20 linhas — rota fina)
src/modules/finance/
  components/
    finance-screen.tsx                  (~70 — shell que compoe)
    finance-header.tsx                  (~40)
    finance-tabs.tsx                    (~30)
    finance-overview.tsx                (~60)
    finance-transactions.tsx            (~80)
    finance-dre.tsx                     (~90)
  hooks/use-finance.ts                  (~120 — estado e orquestracao)
  utils/dre.ts                          (~80 — calculo puro)
  __tests__/dre.test.ts                 (12 testes)
```

```tsx
// finance-screen.tsx — shell limpo
export function FinanceScreen() {
  const finance = useFinance();
  return (
    <div>
      <FinanceHeader {...finance.headerProps} />
      <FinanceTabs tab={finance.tab} onTabChange={finance.setTab} content={finance.tabContent} />
    </div>
  );
}
```

```ts
// utils/dre.ts — logica pura (dinheiro em centavos inteiros, nunca float)
export function calculateGrossProfit(revenueCents: number, costsCents: number): number {
  return revenueCents - costsCents;
}

// __tests__/dre.test.ts
it('receita menos custos', () => {
  expect(calculateGrossProfit(1_000_000, 300_000)).toBe(700_000);
});
```
