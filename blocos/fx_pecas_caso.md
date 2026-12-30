# Peças do caso

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_pecas_caso`
- **Tags:** Produção janeiro
- **Começa em:** apontar

**Descrição:** No caso fictício: apontar as peças que valem virar asset e entrar no Acervo de uso.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** nada
- **Começa quando:** depois de todos os outros itens do mesmo pedido (fim do fluxo)
- **Ao terminar grava:** `pecas_do_caso_no_acervo`
- **Tempo estimado:** 1 dias úteis (palpite; depois vem do histórico)
- **Observações:** Começa depois de todos os outros itens do caso.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "pecas_do_caso_no_acervo"
    ]
  },
  "comeca_quando": {
    "fim_do_fluxo": true
  },
  "observacoes": "Começa depois de todos os outros itens do caso.",
  "precisa_de": [],
  "tempo_estimado_dias": 1
}
```

## Processos do bloco

- **apontar:** Apontar as peças do caso (`ac_pecas_caso`)
- **entrar:** Entrar no Acervo de uso (`ac_entrar_uso`)

## Ligações

- `{"de": "apontar", "folga_dias": 0, "para": "entrar", "para_cada": "{{de.pecas_aprovadas}}", "passa": "peca: {{cada}}", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus).
