# Serviços do cliente (antigo)

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_servicos`
- **Tags:** nenhuma
- **Começa em:** onboarding

**Descrição:** Do pagamento confirmado aos serviços contratados.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

Sem regras por enquanto.

## Processos do bloco

- **onboarding:** Onboarding de cliente (`op_onboarding`)
- **preparacao:** Preparação do serviço (comum a todos) (`sv_comum`)
- **iv:** Identidade visual: pesquisa e direções (`sv_iv`)
- **iv_dev:** Identidade visual: desenvolvimento e manual (`op_iv_desenvolvimento`)
- **extrair:** Extrair o sistema visual do cliente (`op_extrair_sistema`)
- **papelaria:** Papelaria (`sv_papelaria`)
- **landing:** Landing page (`op_landing`)
- **site:** Site institucional (`sv_sites`)
- **video:** Preparação para vídeo (`sv_video`)
- **captacao:** Captação do vídeo (`op_captacao_video`)
- **video_a:** Edição de vídeo A: pessoas falando (`sv_video_a`)
- **video_b:** Edição de vídeo B: organizacional (`sv_video_b`)
- **avaliar_iv:** Avaliação do cliente (`cl_avaliacao`) — avalia: iv_dev
- **alterar_iv:** Alteração da identidade visual (`cl_alteracao_iv`) — versao_de: iv_dev
- **publicar_landing:** Publicar site ou landing page (`cl_publicar_pagina`)
- **publicar_site:** Publicar site ou landing page (`cl_publicar_pagina`)
- **avaliar_landing:** Avaliação do cliente (`cl_avaliacao`) — avalia: landing
- **alterar_landing:** Alteração de página (`cl_alteracao_pagina`) — versao_de: landing
- **avaliar_site:** Avaliação do cliente (`cl_avaliacao`) — avalia: site
- **alterar_site:** Alteração de página (`cl_alteracao_pagina`) — versao_de: site
- **avaliar_roteiro:** Avaliação do cliente (`cl_avaliacao`) — avalia: video
- **alterar_roteiro:** Alteração do roteiro (`cl_alteracao_roteiro`) — versao_de: video
- **alterar_iv_pontual:** Alteração da identidade visual (`cl_alteracao_iv`) — versao_de: iv_dev
- **alterar_landing_pontual:** Alteração de página (`cl_alteracao_pagina`) — versao_de: landing
- **alterar_site_pontual:** Alteração de página (`cl_alteracao_pagina`) — versao_de: site
- **alterar_roteiro_pontual:** Alteração do roteiro (`cl_alteracao_roteiro`) — versao_de: video

## Ligações

- `{"de": "onboarding", "folga_dias": 0, "para": "preparacao", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "preparacao", "folga_dias": 0, "para": "iv", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "iv", "folga_dias": 0, "para": "iv_dev", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "preparacao", "folga_dias": 0, "para": "landing", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "preparacao", "folga_dias": 0, "para": "site", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "preparacao", "folga_dias": 0, "para": "video", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "captacao", "folga_dias": 0, "para": "video_a", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "iv_dev", "folga_dias": 0, "para": "avaliar_iv", "passa": "peca: {{de.identidade_visual}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_iv", "folga_dias": 0, "para": "alterar_iv", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_iv", "folga_dias": 0, "para": "avaliar_iv", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_iv", "folga_dias": 0, "para": "extrair", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "avaliar_iv", "folga_dias": 0, "para": "papelaria", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "landing", "folga_dias": 0, "para": "avaliar_landing", "passa": "peca: (a página pronta)", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_landing", "folga_dias": 0, "para": "alterar_landing", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_landing", "folga_dias": 0, "para": "avaliar_landing", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_landing", "folga_dias": 0, "para": "publicar_landing", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "site", "folga_dias": 0, "para": "avaliar_site", "passa": "peca: (a página pronta)", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_site", "folga_dias": 0, "para": "alterar_site", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_site", "folga_dias": 0, "para": "avaliar_site", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_site", "folga_dias": 0, "para": "publicar_site", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "video", "folga_dias": 0, "para": "avaliar_roteiro", "passa": "peca: (o roteiro)", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_roteiro", "folga_dias": 0, "para": "alterar_roteiro", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_roteiro", "folga_dias": 0, "para": "avaliar_roteiro", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_roteiro", "folga_dias": 0, "para": "captacao", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "avaliar_roteiro", "folga_dias": 0, "para": "video_b", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "avaliar_iv", "folga_dias": 0, "para": "alterar_iv_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_iv_pontual", "folga_dias": 0, "para": "extrair", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "alterar_iv_pontual", "folga_dias": 0, "para": "papelaria", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_landing", "folga_dias": 0, "para": "alterar_landing_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_landing_pontual", "folga_dias": 0, "para": "publicar_landing", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_site", "folga_dias": 0, "para": "alterar_site_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_site_pontual", "folga_dias": 0, "para": "publicar_site", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_roteiro", "folga_dias": 0, "para": "alterar_roteiro_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_roteiro_pontual", "folga_dias": 0, "para": "captacao", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "alterar_roteiro_pontual", "folga_dias": 0, "para": "video_b", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Conversão para o formato do m-hbos 2.0 (23/12/2026): montado a partir das ligações que estavam gravadas em cada processo. Hoje, terminada a Preparação, começam todos os serviços; quem decide quais serviços entram é a etapa 'Conferir os processos de cada serviço' do Onboarding.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): a Identidade visual, a Landing page, o Site e o roteiro do vídeo passam pela Avaliação do cliente; mudança pedida vira a alteração de cada um e volta para a Avaliação. O que vinha depois deles agora vem depois do “aprovado”.

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Só trocou o nome. Fica sem regras, como referência de papelaria, site, landing page e vídeo até cada um ser trabalhado. A entrada e a identidade dele foram substituídas pelos blocos novos, e o centralizador não usa este.
