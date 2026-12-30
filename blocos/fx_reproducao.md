# Reprodução

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_reproducao`
- **Tags:** Produção janeiro
- **Começa em:** reproduzir

**Descrição:** Reproduzir o asset, teste de fidelidade e entrar no Acervo de uso.

- **Recebe:**
  - asset (chave: asset, obrigatoria: sim, tipo: json)
  - ficha de registro (chave: ficha_de_registro, obrigatoria: sim, tipo: texto_longo)

## Regras

- **Precisa de:** nada
- **Começa quando:** no máximo 1 em andamento por categoria
- **Ao terminar grava:** `asset_no_acervo`
- **Tempo estimado:** 3 dias úteis (palpite; depois vem do histórico)
- **Observações:** Uma reprodução por categoria de cada vez, na ordem da prioridade.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "asset_no_acervo"
    ]
  },
  "comeca_quando": {
    "no_maximo_em_andamento": 1,
    "por": "categoria"
  },
  "observacoes": "Uma reprodução por categoria de cada vez, na ordem da prioridade.",
  "precisa_de": [],
  "tempo_estimado_dias": 3
}
```

## Processos do bloco

- **reproduzir:** Reproduzir o asset (`ac_reproduzir`)
- **fidelidade:** Teste de fidelidade (`ac_fidelidade`)
- **entrar:** Entrar no Acervo de uso (`ac_entrar_uso`)

## Ligações

- `{"de": "reproduzir", "folga_dias": 0, "para": "fidelidade", "passa": "reproducao: {{de.reproducao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "fidelidade", "folga_dias": 0, "para": "entrar", "passa": "peca: {{entrega.reproduzir.reproducao}}", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus).
