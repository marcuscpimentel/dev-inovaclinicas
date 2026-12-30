# Agenda do mês

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_conteudo_mes`
- **Tags:** Produção janeiro
- **Começa em:** agenda

**Descrição:** A agenda mensal de conteúdos; ao terminar, põe um Lego de post para cada item.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `estrategia_aprovada`; `identidade_aprovada` ou `sistema_visual_extraido`
- **Começa quando:** 3 dias úteis antes do prazo
- **Ao terminar grava:** nenhum fato
  - item novo: Lego de post, um para cada {{de.agenda}}; passa item: {{cada}}; prazo: antes do começo do mês; quando todos terminarem: `conteudo_do_mes_aprovado`
- **Tempo estimado:** 3 dias úteis (palpite; depois vem do histórico)
- **Observações:** Os posts do mês vão juntos para o cliente aprovar, por isso todos têm prazo antes do mês começar. Regra do mHBOS 2.3: se o contrato tem Identidade visual, espera a identidade nova aprovada (o sistema visual extraído só vale quando o contrato não tem identidade nova).

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [],
    "itens": [
      {
        "bloco": "fx_lego_post",
        "para_cada": "{{de.agenda}}",
        "passa": "item: {{cada}}",
        "prazo_final": "antes do começo do mês",
        "quando_todos_terminarem": "conteudo_do_mes_aprovado"
      }
    ]
  },
  "comeca_quando": {
    "dias_antes_do_prazo": 3
  },
  "observacoes": "Os posts do mês vão juntos para o cliente aprovar, por isso todos têm prazo antes do mês começar. Regra do mHBOS 2.3: se o contrato tem Identidade visual, espera a identidade nova aprovada (o sistema visual extraído só vale quando o contrato não tem identidade nova).",
  "precisa_de": [
    "estrategia_aprovada",
    [
      "identidade_aprovada",
      "sistema_visual_extraido"
    ]
  ],
  "tempo_estimado_dias": 3
}
```

## Processos do bloco

- **agenda:** Agenda mensal de conteúdos (`sv_social`)

## Ligações

Nenhuma: o bloco tem um processo só.

## Anotações

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, cada post começava depois do ponto 'Aprovar a agenda'. Como esse ponto é o fim da Agenda, a ligação parte do término dela, com um post para cada item da agenda.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): cada post vai para a Avaliação do cliente; se pedir mudança, vai para a Alteração de arte e volta para a Avaliação; aprovado, vai para Publicar e registrar.

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Era o fluxo “Conteúdo do mês”, dividido em Agenda do mês, Lego de post e Publicação do mês. Por período (mensal) na receita “Social media”.
