# Project Standards — Agentic AI Skill

> Skill agnóstica de Arquitetura Limpa e Boas Práticas de Desenvolvimento impulsionadas por IA (DDD + SDD + BDD + TDD + PDD).

Esta skill transforma assistentes de IA (Google Antigravity, Cursor, Claude Code, Gemini CLI, Copilot) em um **Arquiteto de Software Automático** que adapta o nível de cerimônia e engenharia ao tamanho exato do seu projeto.

---

## 🚀 Funcionalidades

- **Entrevista de Descoberta (Passo Zero):** Conduz 5 perguntas rápidas para classificar o projeto antes de gerar qualquer código.
- **Escala por Complexidade (Tiers T0 a T4):**
  - **T0 (Documentos/Relatórios):** Foco em clareza, estrutura e evidências (sem burocracia de código).
  - **T1 (Scripts/Automações):** TDD simples e direto (RED → GREEN → REFACTOR).
  - **T2 (Projetos Pequenos):** Specs leves inline + TDD.
  - **T3 (Projetos Médios/SaaS):** SDD + BDD + TDD.
  - **T4 (Sistemas Complexos/ERP):** DDD + SDD + BDD + TDD + PDD completo.
- **Decomposição de Monolitos:** Regra dos 150/200 linhas por arquivo (extração de utils, hooks e subcomponentes).
- **Economia de Tokens:** Estruturação modular que permite às IAs localizarem arquivos rapidamente sem ler a base inteira.

---

## 📁 Estrutura da Skill

```text
project-standards/
├── SKILL.md                          # Instruções principais da skill
├── README.md                         # Este arquivo de apresentação
└── references/
    └── templates-and-examples.md     # Templates de Spec, BDD, Glossário e exemplos reais
```

---

## 🛠️ Como Instalar

### Opção 1: Diretório de Skills Globais (`.agents`)
Copie esta pasta para o diretório agnóstico de skills do seu usuário:

- **Windows:** `C:\Users\<SeuUsuario>\.agents\skills\project-standards`
- **Linux/macOS:** `~/.agents/skills/project-standards`

### Opção 2: Projeto Específico
Copie para a pasta `.agents/skills/project-standards` na raiz do seu projeto.

---

## 💡 Como Usar

Ao iniciar um projeto ou pedir ajuda a uma IA, basta mencionar palavras-chave como:
- *"vamos criar um projeto novo com boas práticas"*
- *"ajude a organizar este projeto"*
- *"quero refatorar este código usando clean architecture"*

A IA ativará a skill e iniciará a **Entrevista de Descoberta**.

---

## 📄 Licença

MIT License — Sinta-se livre para usar, modificar e compartilhar.
