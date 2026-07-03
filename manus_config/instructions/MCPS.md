# MCPS.md — MCP Servers Configurados

## Locais (OpenCode)
filesystem, sequential-thinking, memory, fetch, playwright, context7, tavily, brave-search, github, firecrawl-mcp

## Remotos
| MCP | Endpoint |
|-----|----------|
| vault-brain | `http://56.126.138.7:8093/mcp` |
| vault-brain-public | `https://56-126-138-7.nip.io/vault/mcp` |
| docker-http | `https://56-126-138-7.nip.io/docker/mcp` |
| datajud-http | `https://56-126-138-7.nip.io/datajud/mcp` |
| telegram-http | `https://56-126-138-7.nip.io/telegram/mcp` |
| aws-http | `https://56-126-138-7.nip.io/aws/mcp` |

## MCP Bridge (EC2)
| Porta | Função |
|-------|--------|
| 3300 | MCP Bridge Auth |
| 3311 | MCP Bridge NoAuth |

## Hooks Claude Code (15 ativos)
- **SessionStart:** gsd-check-update.js, gsd-session-state.sh, keyla-brain-reminder.sh, keyla-language-enforcer.sh
- **PreToolUse:** gsd-prompt-guard.js, gsd-read-guard.js, gsd-workflow-guard.js, gsd-validate-commit.sh
- **PostToolUse:** gsd-context-monitor.js, gsd-phase-boundary.sh, keyla-py-compile-validator.sh, keyla-commit-diff-validator.sh
