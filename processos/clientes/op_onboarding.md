# Onboarding de cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_onboarding`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Roda a cada contrato, depois do pagamento. Cria a subpasta do contrato, confere o contrato e põe os serviços contratados na lista do cliente. Pastas gerais, briefing e ficha saíram: o Abrir o cliente e o bloco de entrada fazem isso.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - contrato (chave: contrato, obrigatoria: sim, tipo: referencia)
- **Resultados possíveis:** pronto
- **entrega_de:** t5
- **Blocos:** Onboarding, Serviços do cliente (antigo)

## Etapas (4)

### t1 · Criar a subpasta do contrato

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Cria a subpasta do contrato dentro da pasta do cliente. Ex.: “Dra. Ana / Contrato 2 - Site”.

- **Recebe:**
  - cliente (chave: cliente, de: recebe, valor: cliente)
  - contrato (chave: contrato, de: recebe, valor: contrato)
- **Entrega:**
  - pasta do contrato (chave: pasta_do_contrato, tipo: link)
- **Conexões:**
  - `{"acoes": ["criar_pasta"], "conexao": "drive", "grupo": "arquivos"}`
- **Função:** criar_pastas
- **Funções:**
  - `{"funcao": "criar_pastas", "momento": "durante", "obrigatoria": true, "parametros": [{"nome": "modelo", "origem": "fixo", "valor": "pasta do contrato"}, {"nome": "dentro_de", "origem": "do_processo", "valor": "{{recebe.cliente}}"}, {"nome": "contrato", "origem": "do_processo", "valor": "{{recebe.contrato}}"}], "se_vazio": "avisar"}`

### t4 · Conferir os projetos do contrato

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Confira que cada item do contrato corresponde a um serviço com receita (Identidade visual, Social media e os outros). O que não tiver receita fica anotado para você decidir.

- **Entrega:**
  - serviços do contrato (chave: servicos_do_contrato, tipo: lista)

### pA · Conferir os serviços do contrato

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Confirme a lista de serviços que vão entrar neste contrato. No primeiro contrato, confira também qual bloco de entrada vai começar, pela resposta do Abrir o cliente.

- **Confere as etapas:** t4
- **Itens a conferir:**
  - Subpasta do contrato criada
  - Cada item do contrato tem o seu serviço
  - Nada contratado ficou de fora
- **Entrega:**
  - serviços confirmados (chave: servicos_confirmados, tipo: lista)

### t5 · Pôr os serviços na lista

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Aplica a receita de cada serviço confirmado neste contrato, com a Preparação do serviço refeita neste contrato. Com Social media, aplica também a receita “Publicação”, porque é cliente real. No primeiro contrato, põe também na lista o bloco de entrada que a resposta do Abrir o cliente escolheu.

- **Recebe:**
  - serviços confirmados (chave: servicos_confirmados, de: etapa, valor: pA.servicos_confirmados)
- **Entrega:**
  - itens postos na lista (chave: itens_na_lista, tipo: lista)
- **Função:** aplicar_receita
- **Efeitos:**
  - `{"campo": "um por serviço confirmado", "faz": "aplicar_receita", "tabela": "receita", "valor": "servicos_confirmados"}`

## Anotações do processo

Começa quando a 1ª parcela é paga (acontecimento 'Pagamento confirmado'). Antes: Revisar e ativar o contrato. O lado interno é 'Preparar pastas e acessos internos' (categoria Administrativo, início → início). Na Proposta de parceria não há pagamento: aplicar à mão.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Pagamento confirmado. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): roda a cada contrato, depois do pagamento; NOVO “Criar a subpasta do contrato”; saíram conferir pastas, briefing, resumo na ficha e o ponto da ficha (decisão de 29/12 21h01); “Conferir os processos de cada serviço” virou o ponto “Conferir os serviços do contrato”; NOVO “Pôr os serviços na lista”.

Fase 1 concluída em 29/12/2026.
