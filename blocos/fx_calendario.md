# Calendário do mês

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_calendario`
- **Tags:** Produção janeiro
- **Começa em:** calendario

**Descrição:** O calendário de marketing do mês seguinte; ao terminar, pede os casos novos, os posts da InovaClínicas e as peças de marketing dos casos.

## Regras

- **Precisa de:** `estrategia_da_agencia`; `identidade_aprovada` ou `sistema_visual_extraido`
- **Começa quando:** 3 dias úteis antes do prazo
- **Ao terminar grava:** nenhum fato
  - item novo: Ficha do caso, um para cada {{de.casos_novos}}; passa perfil_do_caso: {{cada}}
  - item novo: Lego de post, um para cada {{de.calendario}} (só dicas, bastidores e depoimentos); passa item: {{cada}}; quando todos terminarem: `conteudo_do_mes_aprovado`
  - item novo: Grade de social media, um para cada {{de.calendario}} (só grades); passa caso: {{cada.caso}}; quando todos terminarem: `conteudo_do_mes_aprovado`
  - item novo: Mockup de identidade, um para cada {{de.calendario}} (só mockups); passa caso: {{cada.caso}}; quando todos terminarem: `conteudo_do_mes_aprovado`
- **Tempo estimado:** 3 dias úteis (palpite; depois vem do histórico)
- **Observações:** A identidade refeita da InovaClínicas vai no mesmo pedido, para o Calendário esperar por ela (ata 24). Regra do mHBOS 2.3: se o contrato tem Identidade visual, espera a identidade nova aprovada (o sistema visual extraído só vale quando o contrato não tem identidade nova).

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [],
    "itens": [
      {
        "bloco": "fx_ficha_caso",
        "para_cada": "{{de.casos_novos}}",
        "passa": "perfil_do_caso: {{cada}}"
      },
      {
        "bloco": "fx_lego_post",
        "para_cada": "{{de.calendario}} (só dicas, bastidores e depoimentos)",
        "passa": "item: {{cada}}",
        "quando_todos_terminarem": "conteudo_do_mes_aprovado"
      },
      {
        "bloco": "fx_grade",
        "para_cada": "{{de.calendario}} (só grades)",
        "passa": "caso: {{cada.caso}}",
        "quando_todos_terminarem": "conteudo_do_mes_aprovado"
      },
      {
        "bloco": "fx_mockup",
        "para_cada": "{{de.calendario}} (só mockups)",
        "passa": "caso: {{cada.caso}}",
        "quando_todos_terminarem": "conteudo_do_mes_aprovado"
      }
    ]
  },
  "comeca_quando": {
    "dias_antes_do_prazo": 3
  },
  "observacoes": "A identidade refeita da InovaClínicas vai no mesmo pedido, para o Calendário esperar por ela (ata 24). Regra do mHBOS 2.3: se o contrato tem Identidade visual, espera a identidade nova aprovada (o sistema visual extraído só vale quando o contrato não tem identidade nova).",
  "precisa_de": [
    "estrategia_da_agencia",
    [
      "identidade_aprovada",
      "sistema_visual_extraido"
    ]
  ],
  "tempo_estimado_dias": 3
}
```

## Processos do bloco

- **calendario:** Calendário de marketing do mês seguinte (`mkt_calendario`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Receita “Marketing da InovaClínicas”, mensal.
