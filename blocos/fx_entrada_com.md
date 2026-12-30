# Entrada com identidade

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_entrada_com`
- **Tags:** Produção janeiro
- **Começa em:** quest_com

**Descrição:** Para o cliente que já tem identidade visual: questionário com identidade, entendimento, avaliação do cliente, extração do sistema visual e a primeira memória da marca, com uma aprovação só.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `cliente_aberto`
- **Ao terminar grava:** `marca_entendida`, `sistema_visual_extraido`
- **Tempo estimado:** 6 dias úteis (palpite; depois vem do histórico)
- **Observações:** Roda também quando o cliente vai contratar identidade nova; nesse caso os serviços do mesmo contrato esperam a identidade nova (mHBOS 2.3).

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "marca_entendida",
      "sistema_visual_extraido"
    ]
  },
  "observacoes": "Roda também quando o cliente vai contratar identidade nova; nesse caso os serviços do mesmo contrato esperam a identidade nova (mHBOS 2.3).",
  "precisa_de": [
    "cliente_aberto"
  ],
  "tempo_estimado_dias": 6
}
```

## Processos do bloco

- **quest_com:** Questionário da marca (com identidade visual) (`ent_quest_com`)
- **entendimento:** Entendimento da marca (`ent_entendimento`)
- **validar:** Avaliação do cliente (`cl_avaliacao`) — avalia: entendimento
- **ajustar:** Ajuste do entendimento da marca (`ent_ajuste`) — versao_de: entendimento
- **ajustar_pontual:** Ajuste do entendimento da marca (`ent_ajuste`) — versao_de: entendimento
- **extrair:** Extrair o sistema visual do cliente (`op_extrair_sistema`)
- **registrar:** Atualizar a memória da marca (`ent_registrar`)

## Ligações

- `{"de": "quest_com", "folga_dias": 0, "para": "entendimento", "passa": "respostas: {{de.respostas}}\narquivos_da_identidade: {{de.arquivos_da_identidade}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "entendimento", "folga_dias": 0, "para": "validar", "passa": "peca: {{de.apresentacao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "ajustar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "ajustar", "folga_dias": 0, "para": "validar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "ajustar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "extrair", "passa": "arquivos_da_identidade: {{entrega.quest_com.arquivos_da_identidade}}", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "ajustar_pontual", "folga_dias": 0, "para": "extrair", "passa": "arquivos_da_identidade: {{entrega.quest_com.arquivos_da_identidade}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "extrair", "folga_dias": 0, "para": "registrar", "passa": "mudancas: entendimento aprovado ({{aprovada.entendimento.entendimento_da_marca}}) e sistema visual ({{de.sistema_visual}})\norigem: Entendimento da marca e Extrair o sistema visual", "resultado": "pronto", "tipo": "termino_inicio"}`

## Anotações

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Decisões de 29/12 21h23–21h24 e 22h00 (Extrair antes do Atualizar).
