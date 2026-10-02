# Referencia: Arquivo de Regras Unico (AGENTS.md + apontadores)

> Carregue este arquivo ao criar ou reorganizar o arquivo de regras do projeto (A1.1,
> B2 Fase 2) ou ao gravar o tier depois da entrevista.

---

## Por que um arquivo so

O mesmo repositorio e trabalhado em varias IDEs de IA (Claude Code, Antigravity, Cursor,
Gemini CLI, Copilot), muitas vezes alternando por cota. Nenhuma lembra da sessao da outra: a
unica memoria compartilhada e o que esta escrito no repo. Regra duplicada em dois arquivos
diverge na primeira edicao.

- **`AGENTS.md` e a fonte unica.** Regra nova, emenda ou revogacao: so aqui.
- **Os outros so apontam**, sem regra propria:

| IDE | Arquivo | Conteudo |
|-----|---------|----------|
| Claude Code | `CLAUDE.md` | `@AGENTS.md` (import) + a ordem de leitura de inicio de sessao |
| Gemini CLI | `GEMINI.md` | `@AGENTS.md` (ou a instrucao "leia AGENTS.md") |
| Cursor | `.cursorrules` ou `.cursor/rules/*.mdc` | "As regras vivem em AGENTS.md — leia antes de agir." |
| Antigravity / Copilot / outras | nativo ou `.github/copilot-instructions.md` | Mesmo apontador |

Confira no harness se ele ja le `AGENTS.md` sozinho — se ler, o apontador e dispensavel.

**Curto de proposito**: regra que nao e lida nao e seguida. Alvo ~150-250 linhas. Detalhe de
procedimento (como trocar o tema, como rodar migration) mora num README da pasta afetada, e o
`AGENTS.md` aponta para ele.

---

## Template de AGENTS.md

```markdown
# AGENTS.md — [Nome do Projeto]

> Regras do projeto para QUALQUER agente/IDE. Arquivo-fonte unico: nao duplique estas
> regras em outro lugar. CLAUDE.md / GEMINI.md / .cursorrules so apontam para ca.

## Antes de tocar em qualquer coisa
Leia, nesta ordem:
1. `STATUS.md` — onde paramos.
2. Este `AGENTS.md` — regras (se a IDE ja o carregou, nao releia).
3. `APRENDIZADOS.md`, se existir — tropecos anteriores.
4. `GLOSSARIO.md` — linguagem do dominio.
5. A spec da fase/pedaco atual em `specs/`.
O plano inteiro so quando precisar do detalhe de uma fase.

## O que e este projeto
[1-3 frases.] Classificacao project-standards: **T[X]** ([metodologias]).

## Stack
[linguagem · framework · banco · testes · CI] — so o que esta no manifesto de dependencias.

## Regras inegociaveis
(IDs estaveis: regra nova entra no fim; nunca renumerar.)

### 1. [Nome da regra]
[2-5 linhas: o que, e por que.] **Trava:** [teste/script que cobra].

### 2. Ciclo de trabalho
GLOSSARIO → SPEC ⏸ → BDD ⏸ → TESTE (falha) → CODIGO → LIMPEZA → VERIFICA → REGISTRA
⏸ = parar e aguardar aprovacao de [dono]. [Se dono nao programador: explicar sem jargao e
dizer exatamente o que testar na tela.]

### 3. Tamanho de arquivo — alerta, nao bloqueio
Alvos: tela 150 · hook 150 · utilidade/rota 200 · teste 300 · funcao 20 linhas/3 args/2 niveis.
Faixas: aviso 100–110% · atencao 110–130% · alto 130–150% · critico >150%.
Excecao: [pasta de codigo gerado], enquanto nao editada a mao.

### 4. Verificacao antes de dizer "pronto"
`[comando da porta]` — sai diferente de zero se qualquer passo reprovar.
Nao cobre: [e2e, migration hospedada, ...] — conferir a parte.

### 5. Quando travar
2 tentativas falhas seguidas → parar, consultar APRENDIZADOS, escrever diagnostico.

### 6. Continuidade entre IDEs
Ao terminar QUALQUER sessao (mesmo interrompida): atualizar STATUS.md. Documento que
diverge do codigo: o codigo manda, e o documento e corrigido no mesmo commit — inclusive
o plano.

## Regra → Trava
| Regra | Trava | Tipo |
|-------|-------|------|
| 1 | [teste/script] | Reprova |
| 3 | [script de tamanho] | Alerta |
| 5 | sem trava — revisao humana | — |

## O que NAO fazer
- Ferramentas/skills de IA dentro do repositorio do produto.
- Plano, decisao ou relatorio guardado so fora do repositorio.
- Funcionalidade fora da fase atual (vai para IDEIAS.md, com triagem e Alocacao).
- Item adiado sem destino (`Alocacao: → Fase N` / `→ sem fase`).
```

---

## Template de CLAUDE.md (apontador)

```markdown
# CLAUDE.md — [Nome do Projeto]

> As regras vivem em AGENTS.md (lido tambem pelas outras IDEs). Este arquivo so existe
> para o Claude Code carregar aquele conteudo automaticamente.

@AGENTS.md

## Antes de comecar qualquer sessao
1. Leia STATUS.md. 2. Leia APRENDIZADOS.md, se existir. 3. Confirme a spec atual em specs/.
Ao terminar: atualize STATUS.md (e APRENDIZADOS.md se algo custou tempo).
```

## Template de GEMINI.md / .cursorrules (apontador)

```markdown
As regras deste projeto vivem em AGENTS.md (fonte unica). Leia AGENTS.md e STATUS.md
antes de qualquer acao. Nao escreva regra aqui.
```
