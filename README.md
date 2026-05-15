# example_cc

Repositório de exemplos e demonstrações do **Claude Code** — a CLI oficial da Anthropic para interagir com Claude diretamente no terminal e no editor.

## O que é o Claude Code?

[Claude Code](https://claude.ai/code) é uma ferramenta de linha de comando que integra o modelo Claude diretamente ao seu fluxo de desenvolvimento. Com ele você pode:

- Explorar e entender bases de código existentes
- Escrever, refatorar e depurar código com auxílio de IA
- Executar tarefas em múltiplos arquivos de uma só vez
- Criar automações e agentes personalizados

## Requisitos

- Node.js 18+
- Conta Anthropic com acesso ao Claude Code

## Instalação

```bash
npm install -g @anthropic-ai/claude-code
```

## Uso básico

```bash
# Iniciar uma sessão interativa
claude

# Executar uma tarefa diretamente
claude "explique o que esse projeto faz"

# Usar em modo não-interativo (CI/CD)
claude --print "gere testes para src/utils.ts"
```

## Estrutura do repositório

```
example_cc/
├── README.md       # Este arquivo
└── ...             # Exemplos serão adicionados aqui
```

## Exemplos planejados

- Geração e refatoração de código
- Automação de tarefas com hooks
- Integração com MCP servers
- Uso da Claude API (Anthropic SDK)

## Recursos úteis

- [Documentação do Claude Code](https://docs.anthropic.com/claude-code)
- [Anthropic API](https://docs.anthropic.com)
- [Reportar problemas](https://github.com/anthropics/claude-code/issues)

## Licença

MIT
