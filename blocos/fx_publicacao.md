# Publicação do mês

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_publicacao`
- **Tags:** Produção janeiro
- **Começa em:** publicar

**Descrição:** Um Publicar e registrar para cada post aprovado do mês, cada um com a data do seu post; você posta no dia.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `conteudo_do_mes_aprovado`
- **Ao terminar grava:** `mes_publicado`
- **Tempo estimado:** 20 dias úteis (palpite; depois vem do histórico)
- **Observações:** Só na combinação do cliente real e da InovaClínicas (receita “Publicação”). Prazo no último post do mês.

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "mes_publicado"
    ]
  },
  "observacoes": "Só na combinação do cliente real e da InovaClínicas (receita “Publicação”). Prazo no último post do mês.",
  "precisa_de": [
    "conteudo_do_mes_aprovado"
  ],
  "tempo_estimado_dias": 20
}
```

## Processos do bloco

- **publicar:** Publicar e registrar (`op_publicar`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Decisão de 29/12 21h16–21h19 e 22h02.
