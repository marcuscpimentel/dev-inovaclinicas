# Estratégia de conteúdo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_estrategia`
- **Começa em:** estrategia

**Descrição:** A estratégia da marca, a avaliação do cliente, as alterações e o registro na ficha.

- **Recebe:**
  - marca (assunto: sim, chave: marca, obrigatoria: não, tipo: referencia)

## Processos do fluxo

- **estrategia:** Estratégia de conteúdo da marca (`est_estrategia_conteudo`)
- **avaliar:** Avaliação do cliente (`cl_avaliacao`) — avalia: estrategia
- **alterar:** Alteração da estratégia (`cl_alteracao_estrategia`) — versao_de: estrategia
- **registrar:** Registrar a estratégia na ficha da marca (`est_registrar_estrategia`)
- **alterar_pontual:** Alteração da estratégia (`cl_alteracao_estrategia`) — versao_de: estrategia

## Ligações

- `{"de": "estrategia", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.estrategia_de_conteudo}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "registrar", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "alterar_pontual", "folga_dias": 0, "para": "registrar", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Mudado em 23/12/2026: fluxo criado. A estratégia aprovada pelo cliente é a que vai para a ficha.
