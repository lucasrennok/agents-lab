# agents-lab

Diário prático de estudo sobre **agentes de IA, automação e engenharia do caos**, com foco em segurança.

O objetivo final é o **Sentinela**: um agente que revisa código atrás de falhas de segurança, resiste a prompt injection e conduz experimentos de caos com guard-rails num ambiente local, gerando relatórios.

## Trilha

O plano completo está em [`docs/Trilha de Agentes.pdf`](docs/). Cada módulo só termina quando o checkpoint é respondido em `notes/`.

| # | Módulo | Status |
| --- | --- | --- |
| 0 | Fundamentos | ⏳ em andamento |
| 1 | Primeiro agente de código | ⬜ |
| 2 | Contexto e instruções | ⬜ |
| 3 | Validação automática, hooks e MCP | ⬜ |
| 4 | Automação e CI | ⬜ |
| 5 | Agente do zero (tool use) | ⬜ |
| 6 | Framework de agentes e subagentes | ⬜ |
| 7 | Segurança de agentes | ⬜ |
| 8 | Engenharia do caos + Sentinela | ⬜ |

## Custo zero

Tudo roda com ferramentas gratuitas:

- **Ollama** com modelos abertos locais (`qwen2.5-coder:7b`, `qwen3:8b`)
- **Aider** como agente de código no terminal
- **MCP** (SDK oficial em TypeScript + MCP Inspector)
- **AI SDK** com `ai-sdk-ollama` para construir agentes
- **GitHub Models** (cota gratuita) e GitHub Actions no CI
- **Semgrep**, **gitleaks**, **Docker** e **Toxiproxy**

## Privacidade

Nada pessoal entra no repositório: nome completo, contatos, caminhos da máquina, chaves ou tokens.

- `.githooks/pre-commit` bloqueia commits com termos pessoais, caminhos absolutos e padrões de segredo.
- Os termos pessoais ficam em `.privacy-patterns`, que está no `.gitignore` e nunca sai da máquina.
- Históricos do agente (`.aider*`) não são versionados, e o `.aider.conf.yml` desliga commits automáticos e atribuição.
- Relatórios usam caminhos relativos ao projeto.

Ativar o hook depois de clonar:

```
git config core.hooksPath .githooks
```

## Estrutura

```
notes/      diário de cada módulo (o que fiz, o que errou, o que aprendi)
docs/       plano de estudos
.githooks/  hook de privacidade
```

As pastas de código (`target/`, `m5-agent-do-zero/` etc.) entram conforme os módulos avançam.
