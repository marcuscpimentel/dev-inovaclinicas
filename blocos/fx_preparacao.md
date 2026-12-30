# Preparação do serviço

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_preparacao`
- **Tags:** Produção janeiro
- **Começa em:** preparacao

**Descrição:** O questionário do serviço, o escopo e o que o cliente já tem, mandado para a memória.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `marca_entendida`
- **Ao terminar grava:** `preparacao_feita`
- **Tempo estimado:** 2 dias úteis (palpite; depois vem do histórico)
- **Observações:** Refeito a cada contrato (o Onboarding pede para refazer).

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "preparacao_feita"
    ]
  },
  "observacoes": "Refeito a cada contrato (o Onboarding pede para refazer).",
  "precisa_de": [
    "marca_entendida"
  ],
  "tempo_estimado_dias": 2
}
```

## Processos do bloco

- **preparacao:** Preparação do serviço (comum a todos) (`sv_comum`)
- **registrar:** Atualizar a memória da marca (`ent_registrar`)

## Ligações

- `{"de": "preparacao", "folga_dias": 0, "para": "registrar", "passa": "mudancas: {{entrega.preparacao.mudancas_para_a_memoria}}\norigem: Preparação do serviço (só se houver mudança)", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Saiu do fluxo “Onboarding e serviços”.
