---
name: trafego
description: Gestão de tráfego de um cliente do OrquestrAI dentro dos limites da agência — planejamento, auditoria, otimização semanal, criação/subida de campanhas e monitoramento no Meta Ads (e Google, se disponível), seguindo o POP 3.4 e a autonomia de cada passo, com cada alteração registrada como entrega. Use para tarefas com skill claude-ads:*, ou quando o usuário pedir para analisar, otimizar ou subir campanhas de um cliente.
---

# Tráfego do cliente, dentro dos limites

**Dinheiro real.** Toda mudança em conta de anúncio gasta ou deixa de gastar verba do cliente. Leia a autonomia antes de qualquer alteração.

## Ferramentas

- **claude-ads** (github.com/AgriciDaniel/claude-ads), se instalada: use os comandos `/ads audit`, `plan`, `optimize`, `create`, `launch`, `monitor`, `report` conforme o passo (`claude-ads:<comando>`).
- Senão, o conector **Meta Ads** do Claude: leitura com `ads_get_ad_entities` e os `ads_insights_*`; alteração com `ads_update_entity`, `ads_create_*`, `ads_activate_entity`.
- Sem nenhum dos dois: diga o que falta e ofereça análise a partir de export (CSV) que o usuário enviar.

## 1. Contexto

1. `ler_cliente` → ativo `meta_conta_anuncio` (use **exatamente** esse `act_…`; nunca adivinhe a conta), `meta_pixel`, `google_ads`; briefing (objetivo, KPIs, público); aprendizados do cliente; verba.
2. `ler_processo` do POP em questão (3.4 otimização, 2.6 planejamento, 2.8 subida, 3.2/3.5 criativos) e `buscar_cerebro` pelos playbooks do nicho (ex.: negócio local, campanhas de mensagem).

## 2. Limites de decisão (POP 3.4 §5) — sempre valem

| ação | pode fazer? |
|---|---|
| Pausar criativo individual | sim, autônomo |
| Mudar verba de conjunto **< 30%** | sim, autônomo |
| Mudar verba de conjunto ≥ 30% | só com aprovação interna |
| Pausar conjunto inteiro | aplicar e **informar** (entra no feedback semanal) |
| Pausar a campanha inteira | só com **aprovação do cliente** |
| Mudar objetivo da campanha ou o funil | **não aplicar** — pedir aprovação do cliente / levar à reunião |
| Criar e subir campanha nova | só com aprovação conforme o passo (no K2: do cliente) |

Se o passo tiver autonomia mais restrita que a tabela, vale o passo.

## 3. Otimização semanal (POP 3.4)

1. Coleta da semana: investimento, impressões, cliques, CTR, CPC, CPM, conversões, CPA, frequência, resultado por criativo e por conjunto. Compare com a semana anterior.
2. Regras do POP §4.2: CTR < 1% → pausar e substituir; 1–1,5% → manter 3 dias; > 1,5% → manter/escalar; frequência > 3 → expandir público ou pausar 7–14 dias; vencedor → duplicar com verba maior mantendo hook e copy; CPA alto → separar problema de criativo × página.
3. Monte a **lista de decisões** (ação, motivo, número que embasa, resultado esperado) e classifique cada uma pela tabela acima.
4. O passo "Propor as decisões" pede aprovação interna: `pedir_aprovacao` com a lista. Com aprovado, aplique **só** o que foi aprovado e o que é autônomo.

## 4. Registrar cada alteração

Para cada mudança aplicada: `registrar_entrega` tipo `otimizacao` (ou `campanha` para criação) com
`Data · Ação · Motivo · Antes → Depois · Resultado esperado` e o id da campanha/conjunto/anúncio. Sem registro, a mudança não aconteceu para a agência (POP 3.4 §4.3).

Padrões novos que se confirmaram (público que baixou o custo, ângulo que venceu no nicho): `registrar_memoria` com `cliente_id` — é isso que deixa o próximo cliente do mesmo nicho melhor.

## Nunca

- Mexer em conta que não seja o ativo registrado do cliente.
- Subir campanha ou aumentar verba sem a aprovação que o passo exige.
- Relatar número que não veio da conta (sem dado, diga "sem dado").
