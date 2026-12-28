# Conteúdo do mês

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_conteudo_mes`
- **Começa em:** agenda

**Descrição:** A agenda do mês e um post para cada item, no formato de cada um.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: não, tipo: referencia)

## Processos do fluxo

- **agenda:** Agenda mensal de conteúdos (`sv_social`)
- **estatico:** Post estático (`op_post_estatico`)
- **carrossel:** Post carrossel (`op_post_carrossel`)
- **story:** Story (`op_story`)
- **publicar_estatico:** Publicar e registrar (`op_publicar`)
- **avaliar_estatico:** Avaliação do cliente (`cl_avaliacao`) — avalia: estatico
- **alterar_estatico:** Alteração de arte (`cl_alteracao_arte`) — versao_de: estatico
- **publicar_carrossel:** Publicar e registrar (`op_publicar`)
- **avaliar_carrossel:** Avaliação do cliente (`cl_avaliacao`) — avalia: carrossel
- **alterar_carrossel:** Alteração de arte (`cl_alteracao_arte`) — versao_de: carrossel
- **publicar_story:** Publicar e registrar (`op_publicar`)
- **avaliar_story:** Avaliação do cliente (`cl_avaliacao`) — avalia: story
- **alterar_story:** Alteração de arte (`cl_alteracao_arte`) — versao_de: story
- **alterar_estatico_pontual:** Alteração de arte (`cl_alteracao_arte`) — versao_de: estatico
- **alterar_carrossel_pontual:** Alteração de arte (`cl_alteracao_arte`) — versao_de: carrossel
- **alterar_story_pontual:** Alteração de arte (`cl_alteracao_arte`) — versao_de: story

## Ligações

- `{"de": "agenda", "folga_dias": 0, "para": "estatico", "para_cada": "{{de.agenda}} (só os itens em formato estático)", "passa": "item: {{item}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "agenda", "folga_dias": 0, "para": "carrossel", "para_cada": "{{de.agenda}} (só os itens em formato carrossel)", "passa": "item: {{item}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "agenda", "folga_dias": 0, "para": "story", "para_cada": "{{de.agenda}} (só os itens em formato story)", "passa": "item: {{item}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "estatico", "folga_dias": 0, "para": "avaliar_estatico", "passa": "peca: {{de.arquivos_do_post}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_estatico", "folga_dias": 0, "para": "alterar_estatico", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_estatico", "folga_dias": 0, "para": "avaliar_estatico", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_estatico", "folga_dias": 0, "para": "publicar_estatico", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "carrossel", "folga_dias": 0, "para": "avaliar_carrossel", "passa": "peca: {{de.arquivos_do_post}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_carrossel", "folga_dias": 0, "para": "alterar_carrossel", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_carrossel", "folga_dias": 0, "para": "avaliar_carrossel", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_carrossel", "folga_dias": 0, "para": "publicar_carrossel", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "story", "folga_dias": 0, "para": "avaliar_story", "passa": "peca: {{de.arquivos_do_post}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_story", "folga_dias": 0, "para": "alterar_story", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_story", "folga_dias": 0, "para": "avaliar_story", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_story", "folga_dias": 0, "para": "publicar_story", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "avaliar_estatico", "folga_dias": 0, "para": "alterar_estatico_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_estatico_pontual", "folga_dias": 0, "para": "publicar_estatico", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_carrossel", "folga_dias": 0, "para": "alterar_carrossel_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_carrossel_pontual", "folga_dias": 0, "para": "publicar_carrossel", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_story", "folga_dias": 0, "para": "alterar_story_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_story_pontual", "folga_dias": 0, "para": "publicar_story", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, cada post começava depois do ponto 'Aprovar a agenda'. Como esse ponto é o fim da Agenda, a ligação parte do término dela, com um post para cada item da agenda.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): cada post vai para a Avaliação do cliente; se pedir mudança, vai para a Alteração de arte e volta para a Avaliação; aprovado, vai para Publicar e registrar.
