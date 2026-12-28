# Prospecção semanal

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `com_prospeccao`
- **Setor:** Comercial
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:40:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** O agente monta a lista da semana por segmento e você contata cada clínica. Trata vários prospects de uma vez; o Acompanhamento de lead trata um só.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Montar a lista da semana

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Clínicas do segmento da semana (padrão: 20), com nome e @ do Instagram.

- **Entrega:**
  - lista de prospects (chave: lista_de_prospects, tipo: lista)
- **Skills:**
  - Lista de prospecção · a criar: Montar a lista semanal de clínicas de um segmento.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Lista de prospecção (a criar)
  > Objetivo: Montar a lista semanal de clínicas de um segmento.
  > Papel: Pesquisador de prospects.
  > Lê do banco: Segmento, quantidade, clientes e leads atuais.
  > Pode: Buscar clínicas e montar a lista.
  > Não pode: Repetir quem já é cliente ou lead.
  > Roteiro: 1) Buscar clínicas do segmento. 2) Tirar quem já está no sistema. 3) Listar nome e @.
  > Para quando: Para no ponto 'Aprovar a lista'.
  > Pronto se: Quantidade pedida; Sem repetidos.
  > Grava no banco: Lista de prospects.
  > Contexto: novo

### pA · Aprovar a lista

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Só clínicas do segmento da semana
  - Nenhuma que já é cliente ou lead em andamento

### t2 · Contatar cada clínica da lista

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Mensagem de abordagem para cada uma; anote quantas foram contatadas.

- **Recebe:**
  - lista de prospects (chave: lista_de_prospects, de: etapa, valor: t1.lista_de_prospects)
- **Conexões:**
  - `{"acoes": [], "conexao": "instagram", "grupo": "api"}`
- **Anotações:**

  > Ferramenta na versão anterior: Instagram

### t3 · Registrar quem respondeu

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Cada clínica que respondeu vira um contato no sistema.


## Anotações do processo

Toda segunda, com prazo até sexta. Depois: um Acompanhamento de lead para cada clínica que responder, quando o contato é registrado (acontecimento 'Novo lead chegou'). Specs: protótipo e cenário S3.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia toda semana. Agora isso está em Fluxos ou em Rotinas e gatilhos.
