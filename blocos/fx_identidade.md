# Identidade visual

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_identidade`
- **Tags:** Produção janeiro
- **Começa em:** pesquisa

**Descrição:** Pesquisa e direções, desenvolvimento e manual, avaliação do cliente, sistema visual para o digital e a identidade aprovada na memória da marca, com uma aprovação só.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `preparacao_feita`
- **Ao terminar grava:** `identidade_aprovada`
- **Tempo estimado:** 8 dias úteis (palpite; depois vem do histórico)

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "identidade_aprovada"
    ]
  },
  "precisa_de": [
    "preparacao_feita"
  ],
  "tempo_estimado_dias": 8
}
```

## Processos do bloco

- **pesquisa:** Identidade visual: pesquisa e direções (`sv_iv`)
- **dev:** Identidade visual: desenvolvimento e manual (`op_iv_desenvolvimento`)
- **avaliar:** Avaliação do cliente (`cl_avaliacao`) — avalia: dev
- **alterar:** Alteração da identidade visual (`cl_alteracao_iv`) — versao_de: dev
- **alterar_pontual:** Alteração da identidade visual (`cl_alteracao_iv`) — versao_de: dev
- **digital:** Sistema visual para o digital (`op_sistema_digital`)
- **registrar:** Atualizar a memória da marca (`ent_registrar`)

## Ligações

- `{"de": "pesquisa", "folga_dias": 0, "para": "dev", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "dev", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.identidade_visual}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "digital", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "alterar_pontual", "folga_dias": 0, "para": "digital", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "digital", "folga_dias": 0, "para": "registrar", "passa": "mudancas: identidade aprovada ({{aprovada.dev.identidade_visual}}) e sistema digital ({{de.sistema_visual_digital}})\norigem: Identidade visual aprovada", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Saiu do fluxo “Onboarding e serviços”. Receita “Identidade visual”.
