# Project Standards — Agentic AI Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![AI Compatibility: Universal](https://img.shields.io/badge/AI%20IDE-Antigravity%20%7C%20Cursor%20%7C%20Claude%20%7C%20Gemini-blue.svg)](#)
[![Methodologies](https://img.shields.io/badge/Methodologies-DDD%20%7C%20SDD%20%7C%20BDD%20%7C%20TDD%20%7C%20PDD-purple.svg)](#)

> Skill agnóstica de **Arquitetura Limpa** e **Boas Práticas de Desenvolvimento** impulsionadas por IA.

Esta skill transforma assistentes de IA (Google Antigravity, Cursor, Claude Code, Gemini CLI, Copilot) em um **Arquiteto de Software Automático** que adapta o nível de cerimônia ao tamanho do projeto — e que cobra cada regra com uma trava automática, não com a memória de quem programa.

---

## 🆕 Novidades (v2)

- **Entrevista só quando precisa:** se o tier já está declarado em `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`/`STATUS.md`, a skill confirma em uma linha e segue. Ao classificar, grava o tier no arquivo de regras.
- **Arquivo de regras único entre IDEs:** `AGENTS.md` é a fonte; `CLAUDE.md`, `GEMINI.md` e `.cursorrules` só apontam para ele.
- **Regra sem trava é intenção, não regra:** tabela Regra → Trava no `AGENTS.md`, e toda trava tem *proveta* (um caso errado de propósito que prova que ela reprova).
- **Trava graduada:** o limite de tamanho virou alerta por faixa (aviso / atenção / alto / crítico), com exceção explícita para código gerado; segurança, tipos e testes continuam reprovando.
- **Porta de verificação única**, com código de saída conferido, e "pronto" que lista o que ela não cobre.
- **Governança de fase (T3/T4):** portão de entrada (o que esta fase herda) e auditoria de fim de fase com checklist de 9 itens — toda constatação vira teste ou trava.
- **Débito roteado:** todo item adiado tem destino grepável (`Alocação: → Fase N`); `DEBITO_TECNICO.md` virou opcional. Ideias entram com triagem de 4 campos.
- **Template de spec enriquecido**, com BDD embutido, fora de escopo com destino, o que o humano confere na tela e correções datadas.
- **Convenção do framework vence a da skill** (ex.: kebab-case em Next.js) e novos anti-patterns (assertiva frouxa, erro que vira lista vazia, stack que não está nas dependências...).
- **SKILL.md enxuta (735 → ~400 linhas)** com divulgação progressiva: o detalhe mora em `references/` e é carregado só no passo em que é usado. Roteamento de modelo atualizado (Fable 5.1 planeja; Opus/Sonnet 5.5 executam).

---

## 🧠 Como Funciona

```mermaid
graph TD
    A[Usuário inicia projeto, pede refatoração ou auditoria] --> T{Tier já declarado no AGENTS.md / STATUS.md?}
    T -->|Sim| K[Confirma em 1 linha e pula a entrevista]
    T -->|Não| B[Passo Zero: Entrevista de Descoberta - 5 Perguntas]
    B --> G0[Grava o tier no arquivo de regras]
    K --> C{Tier}
    G0 --> C
    C -->|T0| D[Documento / Relatório - Sem Código]
    C -->|T1| E[Script / Automação - TDD Direto]
    C -->|T2| F[Projeto Pequeno - Specs Leves + TDD]
    C -->|T3| G[SaaS / Projeto Médio - DDD + SDD + BDD + TDD + governança de fase]
    C -->|T4| H[Sistema Complexo - tudo, com aprovação a cada etapa]
```

---

## 📊 Matriz de Complexidade (Tiers)

A skill aplica **cerimônia proporcional**: evita burocracia em scripts simples e garante rigor técnico em sistemas corporativos.

| Artefato / Prática | T0 | T1 | T2 | T3 | T4 |
|--------------------|:--:|:--:|:--:|:--:|:--:|
| Arquivo de regras único (`AGENTS.md` + apontadores) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Tabela Regra → Trava (com proveta) | ❌ | ❌ | ⚡ | ✅ | ✅ |
| Porta de verificação única | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Pastas por Domínio (DDD) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Glossário (`GLOSSARIO.md`) | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Especificações (`/specs/`) | ❌ | ❌ | ⚡ Inline | ✅ | ✅ |
| Cenários BDD (na spec ou `.bdd.md`) | ❌ | ❌ | ❌ | ✅ UI | ✅ |
| Ciclo TDD | ❌ | ✅ | ✅ | ✅ | ✅ |
| Alerta graduado de tamanho (150 / 150 / 200 / 300) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Decomposição de monólitos | ❌ | ❌ | ⚡ | ✅ | ✅ |
| `STATUS.md` | ❌ | ⚡ | ✅ | ✅ | ✅ |
| Todo adiado com destino (`Alocação: →`) | ❌ | ⚡ | ✅ | ✅ | ✅ |
| `DEBITO_TECNICO.md` | ❌ | ⚡ | ⚡ padrão | ⚡ | ⚡ |
| `IDEIAS.md` com triagem | ❌ | ⚡ | ✅ | ✅ | ✅ |
| `CHANGELOG.md` | ❌ | ❌ | ⚡ | ✅ | ✅ |
| `APRENDIZADOS.md` | ❌ | ❌ | ⚡ | ⚡ | ⚡ |
| Portão de entrada de fase | ❌ | ❌ | ❌ | ✅ | ✅ |
| Auditoria de fim de fase | ❌ | ❌ | ❌ | ✅ | ✅ |
| PDD (modelo usado registrado; `/prompts/` opcional) | ❌ | ❌ | ❌ | ⚡ | ✅ |
| Aprovação humana entre etapas | ❌ | ❌ | ⚡ | ✅ Spec+BDD | ✅ Cada |

> A matriz oficial vive em `SKILL.md` — esta é uma cópia de leitura.

---

## ⚡ Economia de Tokens & Desempenho

- **Divulgação progressiva:** a `SKILL.md` traz o fluxo e as regras; cada referência é carregada só no passo em que é usada.
- **Módulos isolados:** a IA lê e edita apenas a pasta do domínio afetado.
- **Arquivos leves:** alerta graduado a partir de 150–300 linhas, conforme o tipo.
- **Zero regressão:** uma porta de verificação única antes de qualquer "pronto".
- **Memória de continuidade:** `STATUS.md` (retrato de ~100 linhas), destinos dos adiados, `IDEIAS.md` com triagem e, opcionalmente, `APRENDIZADOS.md` — com orçamento de leitura no início da sessão.
- **Roteamento de modelo:** o modelo mais forte planeja (ex.: **Fable 5.1**), modelos fortes e mais baratos executam (**Opus 5.5 / Sonnet 5.5**), o mais barato faz o mecânico (**Haiku 4.5**).

---

## 📁 Estrutura do Repositório

```text
project-standards/
├── SKILL.md                            # Fluxo, matriz de tiers, regras universais e checklists
├── README.md                           # Este arquivo
└── references/
    ├── discovery-interview.md          # Detecção do tier declarado, 5 perguntas, cálculo e gravação do tier
    ├── workflows.md                    # Seções A/B/C/D passo a passo + estrutura de pastas por stack
    ├── agents-md-template.md           # AGENTS.md curto + apontadores CLAUDE.md / GEMINI.md / .cursorrules
    ├── templates-and-examples.md       # Spec (com BDD), Glossário, STATUS, Débito, Ideias, Aprendizados, Changelog, PDD, decomposição
    ├── governance.md                   # Regra → Trava, trava graduada, porta, portão de fase, auditoria, multi-inquilino
    └── model-routing.md                # Modelo e effort por tarefa e por tier (tabela que envelhece)
```

---

## ⚡ Instalação Rápida

### Instalação Global (Recomendada)
Instale na sua pasta de skills agnóstica para uso em qualquer projeto:

```bash
# Windows (PowerShell)
git clone https://github.com/alberthpalhares/project-standards.git "$HOME\.agents\skills\project-standards"

# Linux / macOS
git clone https://github.com/alberthpalhares/project-standards.git ~/.agents/skills/project-standards
```

> O Claude Code lê skills de `~/.claude/skills/` — clone lá (ou crie um link para a pasta
> acima). Evite cópias da skill dentro de projetos (`.claude/skills/`): uma cópia velha pode
> sobrepor a global.

---

## 💡 Como Usar

Ao conversar com sua IA favorita, mencione gatilhos como:
- *"Vamos criar um projeto novo com boas práticas"*
- *"Quero refatorar esta base legada"*
- *"Organize esta ideia seguindo clean architecture"*
- *"Faça a auditoria de fim de fase"* / *"Abra a Fase 3 (portão de fase)"*

A IA ativará a skill, procurará o tier já declarado no projeto e, se não achar, iniciará a **Entrevista de Descoberta**.

---

## 📄 Licença
[MIT](LICENSE) © Alberth Palhares
