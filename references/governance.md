# Referencia: Governanca — Travas, Portoes e Auditoria

> Carregue este arquivo ao montar travas e a porta de verificacao (A1.4 / B2 Fase 2), no
> portao de entrada de fase, na auditoria de fim de fase e em sistemas com isolamento entre
> inquilinos. As licoes abaixo vieram de um ERP multi-tenant real; aqui estao generalizadas.

---

## 1. Regra sem trava e intencao, nao regra

Toda regra inegociavel do `AGENTS.md` aponta para a **maquina que a cobra**: teste, script,
lint, hook de commit ou job do CI. A tabela vive no proprio `AGENTS.md`:

| Regra | Trava | Tipo |
|-------|-------|------|
| R2 Isolamento entre inquilinos | `tests/isolation/` + conformidade do catalogo | Reprova |
| R5 Tamanho de arquivo | `scripts/check-size` no verify e no CI | Alerta |
| R7 Sem cor literal na UI | teste `no-literal-colors` | Reprova |
| R9 Sem segredo no repo | guarda de segredos no CI | Reprova |

Regra sem linha nessa tabela e a primeira suspeita em qualquer auditoria. Quando nao der
para automatizar (ex.: "explicar em linguagem simples"), escreva **"sem trava — revisao
humana"** na coluna: a lacuna fica visivel em vez de escondida.

**Toda trava tem proveta**: um caso errado de proposito (arquivo, migration, fixture) que
prova que ela reprova. Trava que nunca viu vermelho nao conta — pode estar verde porque nao
olha para lugar nenhum. A proveta mora junto da trava e roda na suite.

## 2. Trava graduada: alerta nao e bloqueio

| Reprova (bloqueia merge) | Alerta (avisa, sai com codigo zero) |
|--------------------------|-------------------------------------|
| Seguranca, isolamento, segredo | Tamanho de arquivo e de funcao |
| Tipos (typecheck), testes, build | Complexidade, duplicacao leve |
| Contrato publico, migration invalida | Cobertura abaixo da meta (se o dono quiser) |

**Alvos de tamanho** (iguais em todos os tiers que os aplicam):
view/componente de tela 150 · hook/composable 150 · utilidade/rota/controller/action 200 ·
teste 300 · funcao 20 linhas, 3 argumentos, 2 niveis de aninhamento.

O script de alerta classifica pelo **percentual sobre o alvo** (40 linhas a mais num teste de
300 nao e o mesmo que num componente de 150):

| Faixa | % do alvo | Leitura |
|-------|-----------|---------|
| aviso | 100–110% | anotar; decompor quando mexer de novo |
| atencao | 110–130% | decompor no proximo pedaco que tocar o arquivo |
| alto | 130–150% | decompor nesta fase |
| critico | > 150% | quase sempre sao duas coisas no mesmo arquivo — decompor ja |

Esqueleto do script (qualquer linguagem): lista de categorias na ordem "primeira que casar
vence" (`{nome, alvo, casa(caminho)}`), com a categoria isenta primeiro; varre as pastas de
codigo **e** de teste/scripts; calcula `linhas / alvo`; imprime ordenado do pior para o
melhor; **sai sempre com zero**. Roda na porta de verificacao e no CI.

**Excecao: codigo vendido/gerado** (pecas do shadcn/ui, clientes gerados por OpenAPI,
migrations geradas). Fica numa pasta propria, isenta do alvo, **enquanto nao for editado a
mao**. Comportamento proprio mora fora, num wrapper que obedece ao alvo. Peca editada a mao
perde a isencao e sai da pasta. A excecao e escrita no `AGENTS.md`, com a pasta exata.

## 3. Porta de verificacao unica

Um comando so diz "pronto": `verify.sh`, `make verify`, `just verify` ou o job equivalente.
Ele roda typecheck, lint, testes, build e as travas, e **sai diferente de zero se qualquer
passo reprovar**.

- **Licao**: `npm run a && npm run b` atras de um wrapper de shell (script do package.json
  chamando outro shell, `cmd /c`, pipe para `tee`) pode devolver codigo zero com passo
  vermelho. Prefira um script com `set -euo pipefail` (ou equivalente) chamado direto, e
  confira com a proveta: quebre um teste e veja a porta sair com erro.
- O "pronto" lista **o que a porta NAO cobre** e como aquilo foi conferido: e2e que precisa
  de servidor, migration contra o banco hospedado, conferencia visual, desempenho.
- O CI chama a **mesma** porta. Dois caminhos de verificacao divergem com o tempo.

## 4. Debito roteado: todo adiado tem destino grepavel

Item adiado sem destino e promessa que ninguem recolhe. Formato unico, buscavel:

```
Alocacao: → Fase 4 — [motivo]
Alocacao: → sem fase — [motivo; o que faria entrar]
```

Pode morar em `DEBITO_TECNICO.md` (padrao em T2) **ou** nas tabelas "Fora de escopo" e
"Limites conhecidos" das specs (comum em T3/T4). O que importa e o portao achar com uma
busca. `// TODO` no codigo so com destino: `// TODO(→ Fase 4): paginar no servidor`.

## 5. Triagem de ideia (`IDEIAS.md`)

Ideia nova so entra com quatro campos, preenchidos na hora por quem registra:

1. **O que o plano e as specs ja dizem** — conflito e duplicata nomeados ("contradiz a spec X").
2. **Alocacao** — `→ Fase N` ou `→ sem fase`, com motivo.
3. **Custo de adiar** — o que fica caro se esperar (migration, dado legado, retrabalho).
4. **Aprovacao humana so se a triagem mudar escopo de fase.** Rotina nao precisa de aprovacao.

Limite por entrada (~15 linhas), nao total. Ideia implementada (vira spec) ou descartada **sai**.

## 6. Portao de entrada de fase (T3/T4)

Antes de escrever a spec de uma fase nova, varra **tudo o que aponta para ela**:
- Specs anteriores: "Fase N" nas tabelas "Fora de escopo" e "Limites conhecidos".
- `IDEIAS.md` e `DEBITO_TECNICO.md`: `Alocacao: → Fase N`.
- O plano: a secao da fase **e suas emendas**.

O resultado entra na secao **"O que esta fase herda"** da spec. Spec sem ela nao vai para
aprovacao. Automatize com um script (`check-docs --portao N`) que imprime as linhas achadas
com arquivo e linha — a busca manual falha justamente no item esquecido.

## 7. Auditoria de fim de fase (T3/T4)

Roda **depois** da ultima entrega da fase e **antes** da primeira linha da seguinte — e ali que
consertar ainda e barato e que as travas ainda protegem o que vem. Orce meio dia a um dia.
Nao e revisao do ultimo PR: e a fase inteira, procurando o que passou por todos os testes.

1. **Regra sem trava.** Liste as regras; aponte o teste de cada uma. A que nao tiver e a furada.
2. **Trava que fiscaliza um lado so.** Ha checagem de leitura? Procure a de escrita (e vice-versa).
   Ha checagem de criacao? Procure a de edicao e exclusao.
3. **Teste verde pelo motivo errado.** Assertiva frouxa: `not.toBeNull()`, `toBeTruthy()`,
   `expect(error)` sem conferir codigo/mensagem. Force o erro e veja se e o que voce imagina
   (um teste de "acesso negado" pode passar porque o banco estourou em recursao).
4. **Permissao ampla onde devia ser estreita.** Grant por tabela onde devia ser por coluna;
   papel com escrita onde bastava leitura; coluna que "vem de brinde" e nao aparece em tela.
5. **Guarda cuja varredura e menor que a promessa.** Leia o job: varre so `src/`? So arquivos
   rastreados pelo git? So uma extensao? Compare com o que o texto da regra promete.
6. **Consulta confiando em filtro implicito.** Ex.: confiar que a politica de acesso devolve
   uma linha so, em vez de filtrar pelo inquilino/usuario explicitamente.
7. **Documento que o codigo nao sustenta.** STATUS, AGENTS, specs **e o plano**: releia o que
   a fase tocou e emende o que ela superou.
8. **Rode as travas com proveta.** Confirme que cada uma ainda reprova o caso errado.
9. **Releia os aprendizados da fase.** Padrao que apareceu 3 vezes vira trava agora.

**Toda constatacao vira teste ou trava, nunca paragrafo.** Auditoria que termina em
relatorio e auditoria que a proxima fase repete do zero. O relatorio da auditoria (curto:
achado → trava criada) mora no repositorio.

## 8. Documento que mente e corrigido no mesmo commit

Vale para `STATUS.md`, `AGENTS.md`, specs **e o plano**. Quando uma spec ou decisao supera um
trecho do plano, a emenda entra no plano no mesmo commit — uma nota curta apontando a spec
basta. Divergencia entre documento e codigo: **o codigo manda**, e o documento e corrigido na
hora em que a divergencia e percebida. Spec que mudou na implementacao ganha uma entrada
datada na secao "Correcoes".

## 9. Onde as coisas moram

- **No repositorio**: plano, specs, decisoes, relatorios de auditoria, STATUS, regras. Licao:
  planos guardados na pasta da ferramenta de IA sumiram e ficaram citados no STATUS.
- **Fora do repositorio do produto**: skills, agentes, prompts de sistema e configuracao de
  ferramenta de IA. O repo e do produto; a ferramenta muda.
- **Opcionalmente fora do Git**: o diario de aprendizados, se o dono preferir (secao 12).

## 10. IDs de regra estaveis

Regra nova entra **no fim** da lista ou como principio sem numero. **Nunca renumere.** Licao:
uma renumeracao quebrou ~50 referencias em codigo, testes e CHANGELOG. Regra revogada fica
com o numero e a marca "revogada em [data] — [motivo]".

## 11. Quando travar

Duas tentativas falhas seguidas → **pare**; nao tente a terceira. Consulte o diario de
aprendizados (o tropeco pode ja ter acontecido). Escreva o diagnostico: o que acontece, o que
foi tentado, o que esta ambiguo na spec. Duas falhas indicam spec ruim, nao codigo dificil.

## 12. Memoria de aprendizados (`APRENDIZADOS.md`, opcional)

Historico narrativo de problemas reais: **sintoma → causa raiz → conserto → como evitar**.
Pode ficar fora do Git por decisao do dono (no `.gitignore`); ausencia nao e erro. Tres habitos:
**ler** no inicio da sessao; **escrever** quando algo custou mais que alguns minutos para
diagnosticar (bug ou falha de processo); **reler** na auditoria — padrao 3x vira trava.
Template em `references/templates-and-examples.md`.

## 13. Orcamento de leitura de inicio de sessao (T3/T4)

Meca o que e obrigatorio ler ao abrir uma sessao (linhas de STATUS + AGENTS + aprendizados +
glossario + spec atual). Regras: `STATUS.md` ~100 linhas, retrato e nao diario; **nada lido
duas vezes** — o arquivo de regras ja entra automaticamente em varias IDEs (via `@AGENTS.md`
ou leitura nativa), entao nao o releia; o plano inteiro so quando precisar do detalhe de uma
fase. Anote o total no `STATUS.md`; se crescer de uma fase para a outra, pode — o que ja
virou trava sai do texto, e o "concluido" antigo vai para o CHANGELOG.

## 14. Dono nao programador

Cada ponto de aprovacao explica em linguagem simples **o que muda para quem usa** e diz
**exatamente o que testar na tela**: qual endereco abrir, o que clicar, o que deve aparecer,
o que nao pode aparecer. A spec carrega isso na secao "O que o humano confere na tela".

---

## Padrao opcional: sistemas com isolamento entre inquilinos

Para SaaS multi-tenant (ou qualquer sistema onde um usuario nao pode ver dado de outro):

- **Suite de isolamento como definicao de pronto.** Nenhuma funcionalidade esta pronta sem
  testes que tentam ler, criar, editar e apagar dado de outro inquilino — e falham pelo
  motivo certo (codigo de erro conferido, nao so "deu erro").
- **O identificador do inquilino vem da sessao autenticada, lido no servidor.** Nunca de
  header, query string ou corpo da requisicao.
- **Teste de conformidade sobre o catalogo do banco**, que cobra toda tabela e funcao
  **futura**, nao so as que existem hoje:
  - toda tabela com coluna de inquilino tem controle de acesso por linha ligado (ex.: RLS);
  - toda tabela tem politica de **leitura E escrita** escopada pelo inquilino (nada de
    `with check (true)`);
  - nenhuma politica, grant ou execucao para o papel anonimo;
  - toda funcao nova nasce **sem execucao publica** — revogar o padrao do banco e conceder
    so ao papel autenticado, escrito na migration (o padrao de varios bancos e conceder a todos);
  - coluna sensivel (dado bancario, documento pessoal) fora do grant direto, entregue por
    funcao que confere permissao.
- **Chave administrativa** (que ignora o isolamento) num unico arquivo, com todo uso
  registrado em log de auditoria — idealmente sem uso nenhum.
- Indices compostos comecam pela coluna de inquilino; listagem paginada no servidor.
