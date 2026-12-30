# Revisão do acervo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_revisao_acervo`
- **Tags:** Produção janeiro
- **Começa em:** revisao

**Descrição:** A cada 3 meses: propor o que aposentar e você aprova.

## Regras

- **Precisa de:** nada
- **Começa quando:** 3 dias úteis antes do prazo
- **Ao terminar grava:** `acervo_revisado`
- **Tempo estimado:** 2 dias úteis (palpite; depois vem do histórico)

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "acervo_revisado"
    ]
  },
  "comeca_quando": {
    "dias_antes_do_prazo": 3
  },
  "precisa_de": [],
  "tempo_estimado_dias": 2
}
```

## Processos do bloco

- **revisao:** Revisão do acervo (`ac_revisao`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Receita “Acervo”, a cada 3 meses.
