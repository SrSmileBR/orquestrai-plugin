---
name: kickoff
description: Transforma a transcrição de uma reunião de kickoff (Fathom, Tactiq, Meet) em briefing completo do cliente e ativos registrados no OrquestrAI, e lista o que ainda falta do cliente. Use quando o usuário colar ou apontar uma transcrição de kickoff/reunião de coleta, ou pedir para "preencher o briefing" de um cliente.
---

# Kickoff → briefing e ativos

Entrada: a transcrição (colada, arquivo ou link) e o cliente. Se o cliente não for óbvio, `listar_clientes` e confirme.

## Passos

1. `ler_cliente` — veja o que já existe (briefing, ativos, plano) para **completar, não sobrescrever às cegas**.
2. `buscar_cerebro` por "POP 1.3" e "POP 2.5" — o formato do briefing e o roteiro do K1 são os da agência. Use as seções do POP 1.3 (Sobre o negócio, Público-alvo, Histórico de marketing, Objetivos da parceria, Diferenciais, Estrutura atual, Escopo contratado).
3. Escreva o briefing **só com o que foi dito na reunião**. O que não apareceu vira `— não informado no K1` (nunca invente faturamento, ticket, meta ou público). Cite números exatamente como o cliente falou.
4. `salvar_briefing` com o texto inteiro (substitui o anterior — inclua o que já existia e continua válido).
5. Para cada conta/identificador citado: `salvar_ativo` (conta de anúncio `act_…`, BM, pixel, Instagram, domínio, site, checkout, Google Ads, GA4, Perfil da Empresa). **Nunca** registre senha, código de 2 fatores ou token, mesmo que tenham sido ditos — avise o usuário que foram ditos e não foram salvos.
6. Liste as **pendências do cliente** (materiais, acessos que faltam, decisões) em formato pronto para enviar no grupo.
7. Se a tarefa "Transformar a transcrição em briefing e ativos" (POP 2.5) estiver aberta, conclua-a pela skill **executar-passo** (`concluir_passo` com os itens conferidos).
8. Red flags ditas pelo cliente ("isso não pode acontecer") viram `registrar_memoria` com `cliente_id`.

Responda com: resumo do briefing em 5 linhas, ativos registrados, pendências para o grupo e o que não foi possível confirmar.
