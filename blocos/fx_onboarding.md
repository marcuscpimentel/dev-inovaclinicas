# Onboarding

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_onboarding`
- **Tags:** Produção janeiro
- **Começa em:** onboarding

**Descrição:** A cada contrato: a subpasta do contrato, a conferência dos serviços e a lista dos serviços (e, no primeiro contrato, o bloco de entrada).

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - contrato (chave: contrato, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `cliente_aberto`
- **Ao terminar grava:** `contrato_conferido`
- **Tempo estimado:** 1 dias úteis (palpite; depois vem do histórico)
- **Observações:** O Onboarding aplica as receitas dos serviços confirmados no mesmo contrato e, no primeiro contrato, põe na lista a Entrada com identidade ou a Entrada sem identidade, pela resposta do Abrir o cliente.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "contrato_conferido"
    ]
  },
  "observacoes": "O Onboarding aplica as receitas dos serviços confirmados no mesmo contrato e, no primeiro contrato, põe na lista a Entrada com identidade ou a Entrada sem identidade, pela resposta do Abrir o cliente.",
  "precisa_de": [
    "cliente_aberto"
  ],
  "tempo_estimado_dias": 1
}
```

## Processos do bloco

- **onboarding:** Onboarding de cliente (`op_onboarding`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Receita “Contrato”.
