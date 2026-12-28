# Acompanhamento de lead

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `com_lead`
- **Setor:** Comercial
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:40:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Um lead só: pesquisar, rascunhar a primeira mensagem, aprovar, enviar e fazer os follow-ups. Termina em 'quer proposta' ou 'sem resposta'.

- **Resultados possíveis:** pronto

## Etapas (7)

### t1 · Pesquisar o lead

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Serviços, redes, porte e o que a clínica já posta.

- **Entrega:**
  - perfil do lead (chave: perfil_do_lead, tipo: texto)
- **Skills:**
  - Pesquisa de lead · a criar: Montar o perfil de um lead: serviços, redes e porte.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Pesquisa de lead (a criar)
  > Objetivo: Montar o perfil de um lead: serviços, redes e porte.
  > Papel: Pesquisador comercial.
  > Lê do banco: Contato do lead.
  > Pode: Pesquisar fontes públicas.
  > Não pode: Inventar dado; usar dado pessoal sensível.
  > Roteiro: 1) Ver site e redes. 2) Resumir serviços, porte e o que posta. 3) Apontar um motivo de contato.
  > Para quando: Lead não encontrado: avisa.
  > Pronto se: Perfil com fontes.
  > Grava no banco: Perfil do lead.
  > Contexto: novo

### t2 · Rascunhar a primeira mensagem

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Curta, com um motivo concreto tirado da pesquisa.

- **Recebe:**
  - perfil do lead (chave: perfil_do_lead, de: etapa, valor: t1.perfil_do_lead)
- **Skills:**
  - Mensagem comercial · a criar: Rascunhar a primeira mensagem ou o follow-up para um lead.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Mensagem comercial (a criar)
  > Objetivo: Rascunhar a primeira mensagem ou o follow-up para um lead.
  > Papel: Redator comercial.
  > Lê do banco: Perfil do lead, conversa até aqui.
  > Pode: Rascunhar mensagens curtas.
  > Não pode: Enviar; prometer o que a agência não faz.
  > Roteiro: 1) Ler perfil e histórico. 2) Escrever com um motivo concreto. 3) Encerrar com uma pergunta simples.
  > Para quando: Primeira mensagem para no ponto de aprovação.
  > Pronto se: Curta; Motivo concreto.
  > Grava no banco: Rascunho da mensagem.
  > Contexto: novo

### pA · Aprovar a mensagem

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Tom certo para esse lead
  - Nada prometido que a agência não faz

### t3 · Enviar a mensagem

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O follow-up fica com prazo para alguns dias depois.

- **Conexões:**
  - `{"acoes": [], "conexao": "instagram", "grupo": "api"}`
- **Anotações:**

  > Ferramenta na versão anterior: Instagram

### t4 · Rascunhar o follow-up

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Fica pronto no dia do prazo e vai para as suas tarefas.

- **Skills:**
  - Mensagem comercial · a criar: Rascunhar a primeira mensagem ou o follow-up para um lead.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Mensagem comercial (a criar)
  > Objetivo: Rascunhar a primeira mensagem ou o follow-up para um lead.
  > Papel: Redator comercial.
  > Lê do banco: Perfil do lead, conversa até aqui.
  > Pode: Rascunhar mensagens curtas.
  > Não pode: Enviar; prometer o que a agência não faz.
  > Roteiro: 1) Ler perfil e histórico. 2) Escrever com um motivo concreto. 3) Encerrar com uma pergunta simples.
  > Para quando: Primeira mensagem para no ponto de aprovação.
  > Pronto se: Curta; Motivo concreto.
  > Grava no banco: Rascunho da mensagem.
  > Contexto: novo

### t5 · Enviar o follow-up e registrar a resposta

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Se o lead pediu outra coisa (ex.: 'me liga semana que vem'), a próxima ação vira uma tarefa avulsa.


### pB · Resultado do lead

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t5
- **Itens a conferir:**
  - Quer proposta: segue para Montar proposta
  - Sem resposta depois do último follow-up: volta para a lista que as Oportunidades consultam

## Anotações do processo

Começa quando um contato novo é registrado: vindo da Prospecção, das Oportunidades ou de uma mensagem no Instagram. Depois: Montar proposta, aplicada à mão quando o lead quer proposta. Specs: ARQUITETURA Exemplo B.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Novo lead chegou. Agora isso está em Fluxos ou em Rotinas e gatilhos.
