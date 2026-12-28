# Entrada do cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `fx_entrada`
- **Começa em:** abrir

**Descrição:** Antes de qualquer trabalho: abrir o cliente, questionário da marca, entendimento, validação com o cliente e ficha da marca.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - contrato (chave: contrato, obrigatoria: não, tipo: referencia)

## Processos do fluxo

- **abrir:** Abrir o cliente (`ent_abrir`)
- **quest_sem:** Questionário da marca (sem identidade visual) (`ent_quest_sem`)
- **quest_com:** Questionário da marca (com identidade visual) (`ent_quest_com`)
- **entendimento:** Entendimento da marca (`ent_entendimento`)
- **validar:** Avaliação do cliente (`cl_avaliacao`) — avalia: entendimento
- **ajustar:** Ajuste do entendimento da marca (`ent_ajuste`) — versao_de: entendimento
- **registrar:** Atualizar a memória da marca (`ent_registrar`)
- **ajustar_pontual:** Ajuste do entendimento da marca (`ent_ajuste`) — versao_de: entendimento

## Ligações

- `{"de": "abrir", "folga_dias": 0, "para": "quest_sem", "resultado": "sem_identidade", "tipo": "termino_inicio"}`
- `{"de": "abrir", "folga_dias": 0, "para": "quest_com", "resultado": "com_identidade", "tipo": "termino_inicio"}`
- `{"de": "quest_sem", "folga_dias": 0, "para": "entendimento", "passa": "respostas: {{de.respostas}}\nexemplos: {{de.exemplos}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "quest_com", "folga_dias": 0, "para": "entendimento", "passa": "respostas: {{de.respostas}}\narquivos_da_identidade: {{de.arquivos_da_identidade}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "entendimento", "folga_dias": 0, "para": "validar", "passa": "peca: {{de.apresentacao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "ajustar", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_maior", "tipo": "termino_inicio"}`
- `{"de": "ajustar", "folga_dias": 0, "para": "validar", "passa": "peca: {{de.nova_versao}}", "resultado": "pronto", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "registrar", "passa": "mudancas: {{aprovada.entendimento.entendimento_da_marca}}\norigem: Entendimento da marca aprovado pelo cliente", "resultado": "aprovado", "tipo": "termino_inicio"}`
- `{"de": "validar", "folga_dias": 0, "para": "ajustar_pontual", "passa": "pedido: {{de.comentario}}", "resultado": "alteracao_pontual", "tipo": "termino_inicio"}`
- `{"de": "ajustar_pontual", "folga_dias": 0, "para": "registrar", "passa": "mudancas: {{de.entendimento_da_marca}}\norigem: Entendimento da marca aprovado, com alteração pontual", "resultado": "pronto", "tipo": "termino_inicio"}`

- **Compartilhado:** `[{"chave": "marca", "grava": ["abrir"], "le": ["quest_sem", "quest_com", "entendimento", "registrar"], "tipo": "referencia"}, {"chave": "entendimento_da_marca", "grava": ["entendimento", "ajustar"], "le": ["registrar"], "tipo": "texto_longo"}]`

## Anotações

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Ainda não está ligado ao fluxo dos serviços nem ao pagamento confirmado: isso é o próximo passo. O Onboarding de cliente antigo continua lá, sem mudança, até decidirmos.
