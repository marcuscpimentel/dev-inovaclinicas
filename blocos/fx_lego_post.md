# Lego de post

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_lego_post`
- **Tags:** Produção janeiro
- **Começa em:** template

**Descrição:** Escolher template, post estático, avaliação do cliente e alteração de arte, se pedir. Termina no post aprovado. O mesmo bloco para cliente real, caso fictício e InovaClínicas.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - item da agenda ou do calendário (chave: item, obrigatoria: sim, tipo: json)

## Regras

- **Precisa de:** nada
- **Ao terminar grava:** `post_aprovado`
- **Tempo estimado:** 2 dias úteis (palpite; depois vem do histórico)
- **Observações:** Não põe publicação na lista: o que vem depois do post depende da combinação (decisão de 29/12 22h02). Já preparado para trocar o miolo pelo formato do item; no MVP só Post estático.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "post_aprovado"
    ]
  },
  "observacoes": "Não põe publicação na lista: o que vem depois do post depende da combinação (decisão de 29/12 22h02). Já preparado para trocar o miolo pelo formato do item; no MVP só Post estático.",
  "precisa_de": [],
  "tempo_estimado_dias": 2
}
```

## Processos do bloco

- **template:** Escolher template no acervo (`esc_template`)
- **post:** Post estático (`op_post_estatico`)
- **avaliar:** Avaliação do cliente (`cl_avaliacao`) — avalia: post
- **alterar:** Alteração de arte (`cl_alteracao_arte`) — versao_de: post
- **alterar_pontual:** Alteração de arte (`cl_alteracao_arte`) — versao_de: post

## Ligações

- `{"de": "template", "folga_dias": 0, "para": "post", "passa": "template: {{de.template}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "post", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.arquivos_do_post}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "alterar", "folga_dias": 0, "para": "avaliar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "avaliar", "folga_dias": 0, "para": "alterar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus).
