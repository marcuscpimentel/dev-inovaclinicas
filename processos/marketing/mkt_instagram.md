# Responder mensagens do Instagram

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_instagram`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Ler e responder as mensagens diretas da agência; quem for lead entra no Comercial.

- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Separar as mensagens por assunto

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Lead, cliente, dúvida ou spam.

- **Skills:**
  - Triagem de mensagens · a criar: Separar as mensagens do Instagram por assunto.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Triagem de mensagens (a criar)
  > Objetivo: Separar as mensagens do Instagram por assunto.
  > Papel: Triador.
  > Lê do banco: Mensagens novas.
  > Pode: Classificar.
  > Não pode: Responder.
  > Roteiro: 1) Ler. 2) Classificar em lead, cliente, dúvida ou spam.
  > Pronto se: Toda mensagem classificada.
  > Grava no banco: Lista classificada.
  > Contexto: novo
  > Ferramentas: Instagram

### t2 · Responder as mensagens

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Conexões:**
  - `{"acoes": [], "conexao": "instagram", "grupo": "api"}`
- **Anotações:**

  > Ferramenta na versão anterior: Instagram

### t3 · Registrar quem é lead

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Cada lead vira um contato, e isso começa o Acompanhamento de lead.


## Anotações do processo

Diário é sugestão minha; o protótipo só tinha a tarefa. Sem ponto de ancoragem: as respostas saem de você. Separar por assunto depende de o Claude conseguir ler as mensagens; se não der, a etapa 1 fica sua. A página não tem 'todo dia', por isso é um acontecimento.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Todo dia, de manhã. Agora isso está em Fluxos ou em Rotinas e gatilhos.
