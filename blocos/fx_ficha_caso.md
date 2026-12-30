# Ficha do caso

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_ficha_caso`
- **Tags:** Produção janeiro
- **Começa em:** ficha

**Descrição:** No assunto InovaClínicas: cria a clínica fictícia de um caso novo, a partir do perfil que o Calendário pediu, e abre o caso.

- **Recebe:**
  - perfil do caso (chave: perfil_do_caso, obrigatoria: sim, tipo: json)

## Regras

- **Precisa de:** nada
- **Ao terminar grava:** `caso_aberto`
- **Tempo estimado:** 1 dias úteis (palpite; depois vem do histórico)
- **Observações:** Começa quando o Calendário põe o caso na lista. Abre o caso com Abrir o cliente, Entrada sem identidade, as receitas dos serviços (sem “Publicação”) e as Peças do caso.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "caso_aberto"
    ]
  },
  "observacoes": "Começa quando o Calendário põe o caso na lista. Abre o caso com Abrir o cliente, Entrada sem identidade, as receitas dos serviços (sem “Publicação”) e as Peças do caso.",
  "precisa_de": [],
  "tempo_estimado_dias": 1
}
```

## Processos do bloco

- **ficha:** Ficha de cliente fictício (`mkt_ficticio`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus).
