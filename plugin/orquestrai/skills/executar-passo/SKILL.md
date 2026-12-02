---
name: executar-passo
description: Executa uma tarefa/passo de processo do OrquestrAI do jeito que a agência definiu — lê a instrução, o cliente e o POP, respeita a autonomia (pede aprovação quando exigido), faz o trabalho (inclusive fora do sistema, com a skill indicada) e registra a entrega. Use quando o usuário pedir para "executar", "fazer" ou "tocar" uma tarefa, um passo ou um processo do OrquestrAI, ou citar uma tarefa da Operação.
---

# Executar um passo do OrquestrAI

O OrquestrAI guarda **como a agência trabalha** (processos/POPs, briefing, ativos, aprendizados). Você executa. Nunca troque o padrão da agência pelo seu padrão genérico: se o POP diz como fazer, é assim que se faz.

Ferramentas: servidor MCP `orquestrai` (ler_tarefa, ler_cliente, ler_processo, buscar_cerebro, ler_cerebro_doc, pedir_aprovacao, consultar_aprovacao, registrar_entrega, comentar_tarefa, anexar_link, criar_tarefa, concluir_passo, registrar_memoria, salvar_ativo, salvar_briefing). Se elas não estiverem disponíveis, pare e peça ao usuário para conectar o OrquestrAI (Configurações › Claude).

## 1. Entender antes de agir

1. **Ache a tarefa.** Se o usuário não deu o id: `listar_processos_em_andamento` (filtre por cliente se ele citou um) e confirme qual passo é. Só pegue tarefas com `executor: claude` — as de equipe e cliente você pode ajudar a preparar, mas não conclui.
2. `ler_tarefa` → instrução, checklist, **autonomia**, skill indicada, processo de origem, aprovações já ligadas.
3. `ler_cliente` → plano, briefing, **ativos** (IDs de conta de anúncio, pixel, domínio…), processos em andamento e **aprendizados** desse cliente. Use os ativos; nunca peça senha nem guarde senha.
4. `ler_processo` com o `cliente_id` → o passo no contexto do processo. Se a instrução cita um POP, uma seção ou um playbook: `buscar_cerebro` e `ler_cerebro_doc`.

Se faltar informação essencial (briefing vazio, ativo que não existe), diga exatamente o que falta e pare — não invente dado de cliente.

## 2. Respeitar a autonomia (obrigatório)

| autonomia | o que fazer |
|---|---|
| `autonomo` | Execute. |
| `informar` | Execute e registre a entrega com clareza — a equipe avisa o cliente. |
| `aprovacao_interna` | **Prepare, não aplique.** Monte a proposta (prévia/link, antes → depois, motivo), `pedir_aprovacao` com `nivel: interno` e o `tarefa_id`, e pare. |
| `aprovacao_cliente` | Igual, com `nivel: cliente`. Entregue o `link_do_cliente` ao usuário para ele enviar. Pare. |

Só aplique (publicar página, subir campanha, mudar verba, enviar algo ao cliente) depois que `consultar_aprovacao` responder **aprovado**. Com **ajuste**, corrija conforme a resposta e peça de novo. Isso vale também para ações fora do sistema: nunca gaste verba, publique ou mande mensagem a cliente sem a aprovação que a autonomia exige.

## 3. Fazer o trabalho — skill por capacidade

O campo `skill` da tarefa diz a capacidade. Use a skill do plugin/usuário correspondente:

| skill na tarefa | como executar |
|---|---|
| `briefing-kickoff` | skill **kickoff** deste plugin |
| `site`, `landing-page`, `pagina-de-vendas` | skill **pagina** deste plugin |
| `claude-ads:*` (plan, audit, optimize, create, launch, monitor, report) | skill **trafego** deste plugin |
| `ecommerce` | `raio-x` (pesquisa) → `montar-loja-mentorado` (loja Shopify), se instaladas |
| `feedback-semanal`, `ata-reuniao`, `apresentacao-k2` | escreva você mesmo, a partir das entregas e tarefas da semana (`ler_cliente`) e do POP |
| vazio | siga a instrução do passo |

Se a skill indicada não estiver instalada, diga qual falta e ofereça fazer manualmente seguindo o POP.

## 4. Registrar e concluir

1. `registrar_entrega` para **tudo que foi feito fora do sistema** — título objetivo, `url`, e em alterações: ação, motivo, antes → depois, resultado esperado. Ligue `tarefa_id` e, se houve, `aprovacao_id`.
2. `comentar_tarefa` com um resumo curto do que foi feito (a equipe lê no interior da tarefa) e `anexar_link` para cada coisa produzida (página, relatório, pasta de criativos). Se ficou algo para outra pessoa, crie uma subtarefa (`criar_tarefa` com `pai_id` e `responsavel_id`).
3. `concluir_passo` com `itens_feitos` = os índices do checklist que você **de fato conferiu**. Se algum item não foi verificado, não marque — diga qual e por quê. O sistema recusa checklist incompleto e passo sem aprovação.
4. Se aprendeu algo reaproveitável (um público que funcionou, uma objeção do nicho, um erro a evitar): `registrar_memoria` com `cliente_id`.
5. Diga ao usuário, em poucas linhas: o que foi feito, links, o que ficou aguardando aprovação e qual é o próximo passo do processo (o sistema inicia o processo seguinte sozinho quando este fecha).

## Nunca

- Guardar senha ou token no OrquestrAI.
- Concluir passo de outro executor (equipe/cliente) em nome deles.
- Inventar número, resultado ou dado de cliente.
- Pular a aprovação porque "é rápido" ou "é óbvio".
