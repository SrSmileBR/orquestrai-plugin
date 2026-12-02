---
name: dia
description: Rotina do dia no OrquestrAI — o que precisa de atenção hoje (tarefas atrasadas, aprovações esperando, passos do Claude prontos para executar, cobranças vencidas, chamados) e a proposta do que fazer primeiro. Use quando o usuário pedir "o que tenho hoje", "bom dia", "o que precisa de mim", "resumo do dia" ou abrir a rotina da agência.
---

# O dia da agência

Monte um panorama curto e acionável a partir do OrquestrAI (servidor MCP `orquestrai`). Nada de relatório longo: o usuário quer saber o que fazer agora.

## Coletar (em paralelo quando possível)

- `listar_tarefas` com `apenas_atrasadas: true` e depois sem filtro — separe: atrasadas, vencem hoje, aguardando cliente.
- `listar_processos_em_andamento` — o próximo passo de cada processo; destaque os com `executor: claude` (você pode executar agora).
- `listar_clientes` com `saude: crit` e `warn`.
- `resumo_financeiro` — cobranças vencidas.
- `listar_chamados` — abertos e fora do SLA.
- Aprovações pendentes aparecem em `ler_cliente` de cada cliente com processo rodando; cite as que estão paradas há mais de 1 dia.

## Entregar

1. **Precisa de você hoje** (máx. 5 itens, o mais urgente primeiro): o que é, de quem é, por que agora.
2. **Posso fazer agora** — passos do Claude prontos, com a autonomia de cada um (ex.: "Planejamento de campanhas da Aurora — preparo e peço sua aprovação").
3. **Esperando alguém** — aprovações e itens com o cliente.
4. Pergunte qual executar. Ao escolher, siga a skill **executar-passo**.

Não execute nada que mexa fora do sistema (anúncios, páginas, mensagens) sem o usuário escolher o passo e sem respeitar a autonomia dele.
