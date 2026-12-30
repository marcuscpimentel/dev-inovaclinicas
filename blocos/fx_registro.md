# Registro

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_registro`
- **Tags:** Produção janeiro
- **Começa em:** registrar

**Descrição:** Registrar o asset e priorizar a fila. Termina com o asset na fila, esperando a vez.

- **Recebe:**
  - asset (chave: asset, obrigatoria: sim, tipo: json)

## Regras

- **Precisa de:** nada
- **Ao terminar grava:** `asset_na_fila`
  - item novo: Reprodução; passa asset e ficha de registro; prioridade: {{de.prioridade}}
- **Tempo estimado:** 1 dias úteis (palpite; depois vem do histórico)
- **Observações:** Você começa quando chegam assets.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "asset_na_fila"
    ],
    "itens": [
      {
        "bloco": "fx_reproducao",
        "passa": "asset e ficha de registro",
        "prioridade": "{{de.prioridade}}"
      }
    ]
  },
  "observacoes": "Você começa quando chegam assets.",
  "precisa_de": [],
  "tempo_estimado_dias": 1
}
```

## Processos do bloco

- **registrar:** Registrar o asset (`ac_registrar`)
- **priorizar:** Priorizar a fila (`ac_priorizar`)

## Ligações

- `{"de": "registrar", "folga_dias": 0, "para": "priorizar", "passa": "ficha_de_registro: {{de.ficha_de_registro}}\ncategoria: {{de.categoria}}", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus).
