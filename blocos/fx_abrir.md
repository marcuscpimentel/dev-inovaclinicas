# Abrir o cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_abrir`
- **Tags:** Produção janeiro
- **Começa em:** abrir

**Descrição:** Só no primeiro contrato: a pasta do cliente, a memória da marca em branco e a resposta “tem identidade visual?”.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** nada
- **Ao terminar grava:** `cliente_aberto`
- **Tempo estimado:** 1 dias úteis (palpite; depois vem do histórico)
- **Observações:** Grava “cliente aberto” com a resposta do ponto. No segundo contrato já está atendido.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "cliente_aberto"
    ]
  },
  "observacoes": "Grava “cliente aberto” com a resposta do ponto. No segundo contrato já está atendido.",
  "precisa_de": [],
  "tempo_estimado_dias": 1
}
```

## Processos do bloco

- **abrir:** Abrir o cliente (`ent_abrir`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Receita “Contrato”.
