# Scrum diário

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ges_scrum`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** A revisão do dia: o agente prepara todos os pontos em aberto na rotina das 7h e você decide sobre as listas prontas. Os pontos também aparecem na hora, quando você pede e na varredura; aqui é a revisão, não o único momento.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Preparar todos os pontos em aberto

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Dentro da rotina na nuvem das 7h: para cada ponto em aberto, grava o preparo com o contexto resumido, as opções e a recomendação. Não libera nada.

- **Entrega:**
  - preparo de cada ponto (chave: preparo_de_cada_ponto, tipo: texto)
- **Skills:**
  - Preparo de ponto de ancoragem · a criar: Preparar cada ponto em aberto com contexto, opções e recomendação.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Preparo de ponto de ancoragem (a criar)
  > Objetivo: Preparar cada ponto em aberto com contexto, opções e recomendação.
  > Papel: Guardião dos pontos (D-053).
  > Lê do banco: Pontos em aberto, saídas do trecho, histórico.
  > Pode: Resumir e recomendar.
  > Não pode: Liberar ponto.
  > Roteiro: 1) Ler o ponto e o trecho. 2) Resumir o contexto. 3) Listar opções com efeito. 4) Recomendar com motivo.
  > Para quando: Nunca decide.
  > Pronto se: Opções e recomendação em cada ponto.
  > Grava no banco: Preparo do ponto.
  > Contexto: novo

### t2 · Scrum com o agente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Pelo chat, com as listas que o sistema já entrega: suas tarefas prontas, todos os pontos em aberto (os vencidos primeiro, com o preparo), as falhas e o que mudou desde ontem. Cada ponto que você decide é liberado ali mesmo, no processo dele.


### t3 · Registrar a ata

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > O que não é liberação de ponto (tarefas, prioridades, compromissos) vira a ata, que gera uma sugestão.

- **Skills:**
  - Ata de reunião · a criar: Registrar a ata da conversa com decisões, tarefas e pendências.
- **Contexto:** continua
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Ata de reunião (a criar)
  > Objetivo: Registrar a ata da conversa com decisões, tarefas e pendências.
  > Papel: Secretário.
  > Lê do banco: Conversa da reunião ou do Scrum.
  > Pode: Escrever a ata.
  > Não pode: Aplicar o que não foi aprovado.
  > Roteiro: 1) Listar decisões. 2) Listar tarefas e compromissos. 3) Listar perguntas em aberto.
  > Para quando: Para no ponto 'Aprovar a ata'.
  > Pronto se: Nada além do que foi dito.
  > Grava no banco: Ata (sugestão).
  > Contexto: continua

### pA · Aprovar a ata

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - A ata traz o que foi decidido
  - O que ficou para depois continua nas listas de amanhã
- **Anotações:**

  > Só o que você aprovar na sugestão é aplicado (D-010).

## Anotações do processo

O Cron cria este processo todo dia antes das 7h. A página não tem a opção 'todo dia' em 'Como começa', por isso ficou como acontecimento. Antes: Fechamento do dia anterior. Os pontos de ancoragem são vistos em quatro ritmos (D-053): na hora, quando o trecho fecha (o sistema avisa e o agente prepara); manual, quando você pede 'me lista tudo'; varredura do sistema em horários configurados, sem modelo; e este Scrum diário, a revisão do dia. Só o Scrum é processo; os outros três são regra do sistema ou conversa, e não gastam rotina.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Todo dia, antes das 7h. Agora isso está em Fluxos ou em Rotinas e gatilhos.
