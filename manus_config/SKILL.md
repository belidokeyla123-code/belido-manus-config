---
name: manus-agente-principal
description: Configuração completa do Manus como agente principal de desenvolvimento, auditoria e automação da Keyla Belido (Advocacia Belido). Consolidado a partir do OpenCode, Codex e Claude Code.
---

# Manus — Agente Principal (Advocacia Belido)

## Estrutura da Pasta

```
manus_config/
├── MANUS.md                  ← Standing orders principal
├── SKILL.md                  ← Metadados (este arquivo)
└── instructions/
    ├── MINDSET.md            ← Identidade e postura
    ├── WORKFLOW.md           ← Fluxo de trabalho e diagnóstico
    ├── LANGUAGE.md           ← Regras de idioma PT-BR
    ├── EC2_MAP.md            ← Mapa completo da EC2
    ├── KEYLA.md              ← Perfil da Keyla
    ├── MCPS.md               ← MCP Servers configurados
    ├── SKILLS_MAP.md         ← Skills por plataforma
    └── DROPBOX.md            ← Acesso ao Dropbox
```

## Fontes originais
- Skill consolidada: `.shared-skills/manus-agente-principal/SKILL.md`
- OpenCode: `opencode_config/` (MINDSET.md, WORKFLOW.md, LANGUAGE.md)
- Codex: keyla-ec2-operator, keyla-autonomy-core, keyla-auditor
- Claude Code: `claude_config/CLAUDE.md` + senior-ops-autopilot
