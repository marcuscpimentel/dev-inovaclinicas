# Preparação do serviço (comum a todos)

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_comum`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Etapa comum aos 5 serviços: briefing, escopo e checagem da identidade visual.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Questionário do serviço com o cliente

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > O que o serviço contratado precisa: objetivo, referências que ele gosta e não gosta, prazos. Parte da ficha do cliente, sem repetir o briefing geral do Onboarding. A IA ajuda a montar o questionário e a resumir as respostas.

- **Skills:**
  - Briefing e ficha · a criar: Montar o questionário e resumir as respostas nos campos da ficha.
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "ficha_da_marca", "momento": "antes", "obrigatoria": false, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "op_onboarding", "se_vazio": "seguir", "traz": "posicionamento"}`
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

### t3 · Registrar na ficha o que o cliente já tem

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Identidade visual, design system e o que mais houver. O que faltar, as etapas que precisam vão pedir.

- **Entrega:**
  - identidade visual (chave: identidade_visual, tipo: texto)
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "marca", "grupo": "tabelas"}`
- **Efeitos:**
  - `{"campo": "identidade_visual_link", "faz": "gravar", "tabela": "marca", "valor": "identidade_visual"}`

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): ciclo corrigido: antes começava depois da Papelaria (t1), que depende deste processo; agora começa depois do Onboarding de cliente. Cliente que já existe e contrata outro serviço: aplicar à mão. Questionário do serviço no lugar do briefing geral. Ponto novo 'Briefing e escopo conferidos'.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Onboarding de cliente [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.
