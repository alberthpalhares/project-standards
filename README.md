# Project Standards — Agentic AI Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![AI Compatibility: Universal](https://img.shields.io/badge/AI%20IDE-Antigravity%20%7C%20Cursor%20%7C%20Claude%20%7C%20Gemini-blue.svg)](#)
[![Methodologies](https://img.shields.io/badge/Methodologies-DDD%20%7C%20SDD%20%7C%20BDD%20%7C%20TDD%20%7C%20PDD-purple.svg)](#)

> Skill agnóstica de **Arquitetura Limpa** e **Boas Práticas de Desenvolvimento** impulsionadas por IA.

Esta skill transforma assistentes de IA (Google Antigravity, Cursor, Claude Code, Gemini CLI, Copilot) em um **Arquiteto de Software Automático** que adapta o nível de cerimônia e engenharia ao tamanho exato do seu projeto.

---

## 🧠 Como Funciona

```mermaid
graph TD
    A[Usuário inicia projeto ou pede refatoração] --> B[Passo Zero: Entrevista de Descoberta - 5 Perguntas]
    B --> C{Classificação de Tier}
    C -->|T0| D[Documento / Relatório - Sem Código]
    C -->|T1| E[Script / Automação - TDD Direto]
    C -->|T2| F[Projeto Pequeno - Specs Leves + TDD]
    C -->|T3| G[SaaS / Projeto Médio - SDD + BDD + TDD]
    C -->|T4| H[Sistema Complexo - DDD + SDD + BDD + TDD + PDD]
```

---

## 📊 Matriz de Complexidade (Tiers)

A skill aplica **cerimônia proporcional**: evita burocracia em scripts simples e garante rigor técnico em sistemas corporativos.

| Artefato / Prática | T0 (Doc) | T1 (Script) | T2 (Pequeno) | T3 (Médio) | T4 (Complexo) |
|--------------------|:--------:|:-----------:|:------------:|:----------:|:-------------:|
| Pastas por Domínio (DDD) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Glossário Ubíquo (`GLOSSARIO.md`) | ❌ | ❌ | ❌ | ⚡ Opcional | ✅ Obrigatório |
| Especificações (`/specs/`) | ❌ | ❌ | ⚡ Inline | ✅ | ✅ |
| Cenários BDD (`Given/When/Then`) | ❌ | ❌ | ❌ | ✅ UI | ✅ Geral |
| Ciclo TDD (`RED → GREEN → REFACTOR`) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Limite por arquivo (150/200 linhas) | ❌ | ⚡ 200 | ✅ 150/200 | ✅ 150/200 | ✅ 150/200 |

---

## ⚡ Economia de Tokens & Desempenho

- **Módulos Isolados:** A IA lê e edita apenas a pasta do domínio afetado, sem precisar carregar a base inteira no contexto.
- **Arquivos Leves:** Decomposição obrigatória em componentes/utils de no máximo 150–200 linhas.
- **Zero Regressão:** Validação automatizada por testes antes de considerar qualquer tarefa concluída.

---

## 📁 Estrutura do Repositório

```text
project-standards/
├── SKILL.md                          # Instruções principais da skill
├── README.md                         # Documentação do repositório
└── references/
    └── templates-and-examples.md     # Templates de Spec, BDD, Glossário e exemplos reais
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

---

## 💡 Como Usar

Ao conversar com sua IA favorita, mencione gatilhos como:
- *"Vamos criar um projeto novo com boas práticas"*
- *"Quero refatorar esta base legada"*
- *"Organize esta ideia seguindo clean architecture"*

A IA ativará a skill automaticamente e iniciará a **Entrevista de Descoberta**.

---

## 📄 Licença
[MIT](LICENSE) © Alberth Palhares
