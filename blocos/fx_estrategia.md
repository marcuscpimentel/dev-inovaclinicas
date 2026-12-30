# Estratégia de conteúdo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_estrategia`
- **Tags:** Produção janeiro
- **Começa em:** estrategia

**Descrição:** A estratégia de conteúdo da marca, conferida por você e gravada na memória estratégica. O cliente não aprova a estratégia.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `preparacao_feita`
- **Ao terminar grava:** `estrategia_aprovada`
- **Tempo estimado:** 3 dias úteis (palpite; depois vem do histórico)

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "estrategia_aprovada"
    ]
  },
  "precisa_de": [
    "preparacao_feita"
  ],
  "tempo_estimado_dias": 3
}
```

## Processos do bloco

- **estrategia:** Estratégia de conteúdo da marca (`est_estrategia_conteudo`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Mudado em 23/12/2026: fluxo criado. A estratégia aprovada pelo cliente é a que vai para a ficha.

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Era o fluxo “Estratégia de conteúdo”. Saíram a Avaliação do cliente, a Alteração da estratégia e o Registrar a estratégia (decisão de 29/12 22h07).
