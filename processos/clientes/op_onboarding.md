# Onboarding de cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_onboarding`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Entrada de um cliente novo: pastas, briefing geral da clínica, projetos do contrato e os processos de cada serviço. Organiza outros processos (nível 1).

- **Resultados possíveis:** pronto

## Etapas (6)

### t1 · Conferir as pastas do cliente no Drive

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O sistema cria a estrutura de pastas pelo modelo; aqui você confere e guarda o link.

- **Entrega:**
  - pasta do cliente (chave: pasta_do_cliente, tipo: link)
- **Conexões:**
  - `{"acoes": [], "conexao": "drive", "grupo": "arquivos"}`
- **Anotações:**

  > Ferramenta na versão anterior: Google Drive

### t2 · Enviar o briefing geral e receber as respostas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Sobre a clínica como um todo: objetivos, público, concorrentes, o que gosta e o que não gosta. O questionário de cada serviço fica na Preparação do serviço.

- **Entrega:**
  - respostas do briefing (acrescentado: sim, chave: respostas_do_briefing, tipo: texto)
- **Skills:**
  - Briefing e ficha · a criar: Montar o questionário e resumir as respostas nos campos da ficha.
- **Anotações:**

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

### t3 · Resumir o briefing na ficha do cliente

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Resume as respostas nos campos da ficha.

- **Recebe:**
  - respostas do briefing (chave: respostas_do_briefing, de: etapa, valor: t2.respostas_do_briefing)
- **Entrega:**
  - público (chave: publico, tipo: texto)
  - posicionamento (chave: posicionamento, tipo: texto)
  - tom de voz (chave: tom_de_voz, tipo: texto)
- **Skills:**
  - Briefing e ficha · a criar: Montar o questionário e resumir as respostas nos campos da ficha.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "marca", "grupo": "tabelas"}`
- **Efeitos:**
  - `{"campo": "publico", "faz": "gravar", "tabela": "marca", "valor": "publico"}`
  - `{"campo": "posicionamento", "faz": "gravar", "tabela": "marca", "valor": "posicionamento"}`
  - `{"campo": "tom_de_voz", "faz": "gravar", "tabela": "marca", "valor": "tom_de_voz"}`
- **Anotações:**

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

### pA · Ficha do cliente conferida

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - O resumo bate com as respostas do cliente
  - Público, posicionamento e tom de voz preenchidos

### t4 · Conferir os projetos do contrato

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O sistema cria um projeto por item do contrato; aqui você confere.


### t5 · Conferir os processos de cada serviço

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O sistema aplica o processo de cada serviço do contrato; aqui você confere se faltou algum.


## Anotações do processo

Começa quando a 1ª parcela é paga (acontecimento 'Pagamento confirmado'). Antes: Revisar e ativar o contrato. O lado interno é 'Preparar pastas e acessos internos' (categoria Administrativo, início → início). Na Proposta de parceria não há pagamento: aplicar à mão.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Pagamento confirmado. Agora isso está em Fluxos ou em Rotinas e gatilhos.
