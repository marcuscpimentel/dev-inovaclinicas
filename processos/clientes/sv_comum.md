# Preparação do serviço (comum a todos)

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_comum`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Etapa comum aos 5 serviços: briefing, escopo e checagem da identidade visual.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
  - quem responde (chave: quem_responde, obrigatoria: não, tipo: opcao)
- **Resultados possíveis:** pronto
- **entrega_de:** t1
- **Memória:** manda mudanças para a parte “memória da marca”; lê a parte “memória da marca”
- **Blocos:** Preparação do serviço, Serviços do cliente (antigo)

## Etapas (4)

### t1 · Questionário do serviço com o cliente

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Quem faz vem do cliente:** `quem_responde`
- **Instruções:**

  > O que o serviço contratado precisa: objetivo, referências de que ele gosta e não gosta, prazos. Leia a memória da marca e não repita o que o Questionário da marca já perguntou. A IA ajuda a montar o questionário e a resumir as respostas. Quem responde vem do cliente: no real, o cliente; no caso fictício, a IA, como a clínica, a partir da Ficha de cliente fictício; na InovaClínicas, você.

- **Recebe:**
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
- **Entrega:**
  - questionário do serviço respondido (chave: questionario_do_servico, tipo: texto_longo)
- **Skills:**
  - Briefing e ficha · a criar: Montar o questionário e resumir as respostas nos campos da ficha.
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Anotações:**

  > Ideia acrescentada pelo Claude no rascunho.
  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): antes 'Briefing e questionário completo com o cliente'; o briefing geral da clínica (público, tom de voz, concorrentes) passou para o Onboarding de cliente.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Briefing e ficha (a criar)
  > Objetivo: Montar o questionário e resumir as respostas nos campos da ficha.
  > Papel: Entrevistador: transforma respostas soltas em ficha organizada.
  > Lê do banco: Respostas do cliente; ficha atual.
  > Pode: Montar perguntas; resumir respostas.
  > Não pode: Inventar dado que o cliente não disse.
  > Roteiro: 1) Montar o questionário (só o que falta na ficha). 2) Ler as respostas. 3) Resumir em público, posicionamento, tom de voz e objetivos.
  > Para quando: Resposta ambígua: anota a dúvida para o ponto.
  > Pronto se: Cada campo com a resposta de onde saiu.
  > Grava no banco: Campos da ficha.
  > Contexto: novo

### t2 · Confirmar escopo, prazo e número de revisões

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Antes de começar.

- **Anotações:**

  > Ideia acrescentada pelo Claude no rascunho.

### pA · Briefing e escopo conferidos

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1, t2
- **Itens a conferir:**
  - O resumo do questionário confere com as respostas
  - Escopo, prazo e número de revisões combinados com o cliente
- **Anotações:**

  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): ponto novo.

### t3 · Mandar para a memória o que o cliente já tem

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Liste o que o cliente já tem (identidade visual, design system e o que mais houver) e mande como mudança para o Atualizar a memória da marca, sem gravar direto.

- **Entrega:**
  - mudanças para a memória (chave: mudancas_para_a_memoria, tipo: texto_longo)
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "marca", "grupo": "tabelas"}`

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): ciclo corrigido: antes começava depois da Papelaria (t1), que depende deste processo; agora começa depois do Onboarding de cliente. Cliente que já existe e contrata outro serviço: aplicar à mão. Questionário do serviço no lugar do briefing geral. Ponto novo 'Briefing e escopo conferidos'.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Onboarding de cliente [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): quem responde vem do cliente (ata 59; decisão de 29/12 21h21); entrega o questionário do serviço (teste 5); não grava mais a ficha, manda a mudança para o Atualizar a memória da marca.

Fase 1 concluída em 29/12/2026.
