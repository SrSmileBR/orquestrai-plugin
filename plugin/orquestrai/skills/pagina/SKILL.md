---
name: pagina
description: Cria landing page, página de vendas ou site de um cliente do OrquestrAI seguindo o POP da agência (6.1, 6.2, 6.3) — com briefing, identidade e ativos do cliente, pixel instalado, prévia publicada, aprovação do cliente pelo link e publicação final registrada. Use para tarefas com skill site, landing-page ou pagina-de-vendas, ou quando o usuário pedir uma página/site para um cliente.
---

# Página de cliente, do briefing ao ar

Esta skill é o motor; o **padrão é da agência** e vem do OrquestrAI. Leia antes de construir.

## 1. Contexto (não pule)

1. `ler_tarefa` (se veio de um processo) e `ler_cliente` — briefing, plano, **ativos**: `dominio`, `site`, `meta_pixel`, `ga4`, `google_tag`, `checkout`, `instagram`. Aprendizados do cliente também.
2. `ler_processo` do POP certo com `cliente_id`: **POP 6.1** (landing page), **POP 6.2** (página de vendas), **POP 6.3** (site). O POP define a estrutura (ex.: os 12 blocos da página de vendas), os requisitos técnicos e o checklist — siga-os literalmente.
3. `buscar_cerebro` por padrões de copy, nicho e cases da agência.
4. Se faltar item do briefing do POP (produto, preço, público, garantia, depoimentos, domínio…), liste o que falta e pare. Não invente depoimento, número, garantia nem escassez.

## 2. Construir

- Pasta do projeto: `~/Agencia e Servicos/Clientes/<nome do cliente>/<tipo>-<slug>/` (crie se não existir). Página estática (HTML/CSS/JS) salvo pedido diferente.
- Visual: use as skills de design instaladas (`high-end-visual-design`, `design-taste-frontend`, `minimalist-ui`…) a partir da identidade do cliente. Mobile primeiro.
- Rastreamento: instale o pixel do ativo `meta_pixel` (PageView + Lead ou Purchase conforme o POP) e GA4/tag se houver ativo. Sem ativo de pixel: avise, não invente ID.
- Checkout/CTA: o link do ativo `checkout` ou o WhatsApp do briefing.
- Confira o checklist do passo item a item (PageSpeed, SSL, formulário…). Rode o que der para rodar localmente; o que só dá para conferir publicado, confira depois da prévia.

## 3. Prévia e aprovação

1. Publique a **prévia** — padrão: `npx vercel deploy` na pasta (URL de preview). Sem Vercel configurado, use o que o usuário indicar; nunca publique no domínio do cliente nesta etapa.
2. `registrar_entrega` (tipo `pagina`) com a URL da prévia.
3. A autonomia do passo manda: em geral a revisão interna vem antes (`pedir_aprovacao` nível `interno`) e a publicação exige o cliente (`nivel: cliente`, com a prévia no `link` e a proposta resumida). Entregue o link do cliente ao usuário. **Pare** até `consultar_aprovacao` dizer aprovado.

## 4. Publicar (só aprovado)

1. Publicação final (`npx vercel deploy --prod` / domínio do cliente), teste de novo na URL definitiva: pixel disparando, links, formulário/checkout (compra de teste quando o POP pede).
2. `salvar_ativo` tipo `site` com a URL final.
3. `registrar_entrega` com a URL final e o `aprovacao_id`.
4. `concluir_passo` com os itens conferidos. Avise o gestor de tráfego da URL nova (o POP pede para atualizar anúncios e bio).
