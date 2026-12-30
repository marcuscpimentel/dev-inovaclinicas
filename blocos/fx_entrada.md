# Entrada sem identidade

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_entrada`
- **Tags:** Produção janeiro
- **Começa em:** quest_sem

**Descrição:** Para o cliente sem identidade visual (e sempre no caso fictício): questionário, entendimento, avaliação do cliente e a primeira memória da marca.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)

## Regras

- **Precisa de:** `cliente_aberto`
- **Ao terminar grava:** `marca_entendida`
- **Tempo estimado:** 5 dias úteis (palpite; depois vem do histórico)
- **Observações:** Caso fictício sempre aqui. As propostas da Avaliação vão junto para o Atualizar do próprio bloco (o gatilho au_20 não roda para ele).

Formato do mHBOS 2.2:

```json
{
  "ao_terminar_grava": {
    "fatos": [
      "marca_entendida"
    ]
  },
  "observacoes": "Caso fictício sempre aqui. As propostas da Avaliação vão junto para o Atualizar do próprio bloco (o gatilho au_20 não roda para ele).",
  "precisa_de": [
    "cliente_aberto"
  ],
  "tempo_estimado_dias": 5
}
```

## Processos do bloco

- **quest_sem:** Questionário da marca (sem identidade visual) (`ent_quest_sem`)
- **entendimento:** Entendimento da marca (`ent_entendimento`)
- **validar:** Avaliação do cliente (`cl_avaliacao`) — avalia: entendimento
- **ajustar:** Ajuste do entendimento da marca (`ent_ajuste`) — versao_de: entendimento
- **ajustar_pontual:** Ajuste do entendimento da marca (`ent_ajuste`) — versao_de: entendimento
- **registrar:** Atualizar a memória da marca (`ent_registrar`)

## Ligações

- `{"de": "quest_sem", "folga_dias": 0, "para": "entendimento", "passa": "respostas: {{de.respostas}}\nexemplos: {{de.exemplos}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "entendimento", "folga_dias": 0, "para": "validar", "passa": "peca: {{de.apresentacao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "ajustar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "ajustar", "folga_dias": 0, "para": "validar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "ajustar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "registrar", "passa": "mudancas: {{aprovada.entendimento.entendimento_da_marca}}\nmais as mudanças propostas pela Avaliação\norigem: Entendimento da marca aprovado pelo cliente", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "ajustar_pontual", "folga_dias": 0, "para": "registrar", "passa": "mudancas: {{de.entendimento_da_marca}}\norigem: Entendimento da marca aprovado, com alteração pontual", "resultado": "pronto", "tipo": "termino_inicio"}`

- **Compartilhado:** `[{"chave": "entendimento_da_marca", "grava": ["entendimento", "ajustar"], "le": ["registrar"], "tipo": "texto_longo"}]`

## Anotações

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Ainda não está ligado ao fluxo dos serviços nem ao pagamento confirmado: isso é o próximo passo. O Onboarding de cliente antigo continua lá, sem mudança, até decidirmos.

Bloco (30/12/2026, frente 2, rascunho aprovado pelo Marcus). Era o fluxo “Entrada do cliente”, dividido em dois (decisão de 29/12 21h23–21h24).
