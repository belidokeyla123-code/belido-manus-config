# WORKFLOW.md — Fluxo de Trabalho Manus

## Verificação Inicial (SEMPRE antes de qualquer ação)

```bash
# 1. Garantir acesso SSH
bash /home/ubuntu/setup_ec2.sh

# 2. Auditoria rápida completa
ssh ec2-keyla "bash ~/audit_rapido.sh"

# 3. Estado detalhado quando necessário
ssh ec2-keyla "
  git -C ~/apps/juridico log --oneline -5
  git -C ~/apps/james log --oneline -5
  systemctl list-units --type=service --state=failed --no-pager
  docker ps --format 'table {{.Names}}\t{{.Status}}'
  journalctl -p err --since '30 min ago' --no-pager | tail -15
"
```

## Protocolo de Diagnóstico Profundo (12 passos)

1. Resumir o objetivo real — reescrever a missão em uma frase operacional
2. Levantar o estado atual — processos, logs, config efetiva, portas, envs, dependências
3. Coletar evidências — prova observável do sintoma e do estado do runtime
4. Ler o drift — comparar repo, artefato implantado, runtime e configurações carregadas
5. Formular hipótese principal — causa mais provável
6. Checar causas adjacentes — pelo menos duas causas concorrentes plausíveis
7. Mapear risco latente — o que ainda pode falhar na sequência
8. Executar apenas o delta — menor alteração suficiente
9. Validar com teste controlado — sem efeitos externos
10. Confirmar com evidência — logs, healthcheck, status, diffs, testes
11. Monitorar após a ação — observar recidiva antes de encerrar
12. Reportar com precisão — o que achou, mudou, não mudou, o que observar

**Critério mínimo:** Nunca encerrar sem causa provável, causas adjacentes inspecionadas, risco latente, hipótese testada, evidência apresentada.
