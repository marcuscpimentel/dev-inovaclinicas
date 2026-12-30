# Mockup de identidade

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_mockup`
- **Tags:** nenhuma
- **Começa em:** template

**Descrição:** Escolher template, criar o mockup com a identidade aprovada de um caso, avaliação (você) e alteração de arte, se pedir.

## Regras

- **Precisa de:** nada
- **Chega de outro assunto:** ["identidade_do_caso_aprovada"]
- **Ao terminar grava:** `mockup_aprovado`
- **Tempo estimado:** 1 dias úteis (palpite; depois vem do histórico)
- **Observações:** Espera a identidade aprovada do caso. A publicação vem pela Publicação do mês da InovaClínicas. Miolo depois (ata 55).

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "mockup_aprovado"
    ]
  },
  "chega_de_outro_assunto": [
    "identidade_do_caso_aprovada"
  ],
  "observacoes": "Espera a identidade aprovada do caso. A publicação vem pela Publicação do mês da InovaClínicas. Miolo depois (ata 55).",
  "precisa_de": [],
  "tempo_estimado_dias": 1
}
```

## Processos do bloco

- **template:** Escolher template no acervo (`esc_template`)
- **criar:** Criar o mockup de identidade (`mkt_mockup`)
- **avaliar:** Avaliação do cliente (`cl_avaliacao`) — avalia: criar
- **alterar:** Alteração de arte (`cl_alteracao_arte`) — versao_de: criar
- **alterar_pontual:** Alteração de arte (`cl_alteracao_arte`) — versao_de: criar

## Ligações

- `{"de": "template", "folga_dias": 0, "para": "criar", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "criar", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.arquivo_da_peca}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus).
