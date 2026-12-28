# Peça gráfica avulsa

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_peca_avulsa`
- **Começa em:** peca

**Descrição:** A peça, a avaliação do cliente e as alterações até aprovar.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: não, tipo: referencia)

## Processos do fluxo

- **peca:** Peça gráfica avulsa (`op_peca_avulsa`)
- **avaliar_peca:** Avaliação do cliente (`cl_avaliacao`) — avalia: peca
- **alterar_peca:** Alteração de arte (`cl_alteracao_arte`) — versao_de: peca
- **alterar_peca_pontual:** Alteração de arte (`cl_alteracao_arte`) — versao_de: peca

## Ligações

- `{"de": "peca", "folga_dias": 0, "para": "avaliar_peca", "passa": "peca: {{de.arquivo_da_peca}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_peca", "folga_dias": 0, "para": "alterar_peca", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar_peca", "folga_dias": 0, "para": "avaliar_peca", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar_peca", "folga_dias": 0, "para": "alterar_peca_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`

## Anotações

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): fluxo criado para ligar a peça à Avaliação do cliente.
