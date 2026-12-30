# Ficha de cliente fictício

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_ficticio`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:50:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Cria a clínica inventada de um caso novo, a partir do perfil que o Calendário de marketing pediu, e abre o caso.

- **Recebe:**
  - perfil do caso (do Calendário) (chave: perfil_do_caso, obrigatoria: sim, tipo: json)
- **Resultados possíveis:** pronto
- **Blocos:** Ficha do caso

## Etapas (3)

### t2 · Criar a persona e a ficha

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Construa a clínica como uma pessoa de verdade: quem é a dona, a história, o público, como fala, o que quer da marca, do que gosta e do que não gosta, os concorrentes da cidade e um problema real de comunicação. Precisa ser rica e coerente, porque a IA vai responder como essa clínica no Questionário da marca, no Questionário do serviço e na Conversa consultiva da estratégia. Varie de verdade em relação aos casos anteriores (nicho, cidade, estilo). Não crie identidade visual: o caso começa sem identidade.

- **Recebe:**
  - perfil do caso (chave: perfil_do_caso, de: recebe, valor: perfil_do_caso)
- **Entrega:**
  - ficha da persona (chave: ficha_da_persona, tipo: texto_longo)
- **Skills:**
  - Persona de cliente fictício · a criar: Criar uma clínica fictícia para testes.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Persona de cliente fictício (a criar)
  > Objetivo: Criar uma clínica fictícia para testes.
  > Papel: Criador de persona.
  > Lê do banco: Tipo de clínica e objetivo do teste.
  > Pode: Criar persona e ficha.
  > Não pode: Usar nome de clínica real.
  > Roteiro: 1) Ler o pedido. 2) Criar a persona. 3) Montar a ficha.
  > Para quando: Para no ponto 'Aprovar a ficha'.
  > Pronto se: Claramente fictícia.
  > Grava no banco: Ficha fictícia.
  > Contexto: novo

### pA · Aprovar a ficha

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Clínica coerente e rica o bastante para responder como cliente
  - Diferente dos casos anteriores
  - Sem identidade visual

### t3 · Cadastrar como cliente fictício

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Abre o caso com o campo “fictício”, põe na lista o Abrir o cliente, a Entrada sem identidade, a receita de cada serviço pedido (sem a receita “Publicação”: os posts do caso não são publicados) e, no fim, as Peças do caso; liga o caso ao item do Calendário que o pediu. A ficha da persona fica no caso e só a IA a usa para responder.

- **Entrega:**
  - caso aberto (chave: caso, tipo: referencia)
- **Função:** abrir_caso
- **Efeitos:**
  - `{"campo": "ficticio_ou_real = fictício", "faz": "abrir_centralizador", "tabela": "cliente", "valor": "ficha_da_persona"}`
  - `{"campo": "serviços do perfil", "faz": "aplicar_receita", "tabela": "receita", "valor": "perfil_do_caso"}`

## Anotações do processo

Depois: testes de processos novos (Estruturar processo novo, na Melhoria contínua). Specs: D-017.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): o perfil vem do Calendário (ata 26, 89); saiu “Definir o tipo de clínica”; a persona é usada pela IA para responder como a clínica (decisão de 29/12 21h21); “Cadastrar” virou automático e abre o caso.

Fase 1 concluída em 29/12/2026.
