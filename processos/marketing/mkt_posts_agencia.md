# Posts da agência em formatos fixos

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_posts_agencia`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** A agenda da própria marca: escolhe os temas da semana e aplica os mesmos Post carrossel, Post estático e Story, com dono a agência. Não cria modelo novo de post.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto

## Etapas (2)

### t1 · Definir os temas dos posts da semana

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Um tema por formato fixo da semana (ex.: carrossel na segunda, estático na quinta), sem repetir o que foi postado há pouco.

- **Skills:**
  - Agenda de conteúdo · a criar: Distribuir os conteúdos do período por data, tipo e pilar.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "pilar", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "estrategia_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "est_estrategia_conteudo", "se_vazio": "esperar", "traz": "estratégia de conteúdo"}`
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Agenda de conteúdo (a criar)
  > Objetivo: Distribuir os conteúdos do período por data, tipo e pilar.
  > Papel: Planejador editorial.
  > Lê do banco: Estratégia de conteúdo da marca, entregáveis previstos, publicações recentes.
  > Pode: Propor datas, tipo, pilar e tema de cada item.
  > Não pode: Repetir tema recente; pôr dois posts no mesmo dia.
  > Roteiro: 1) Ler a estratégia e o histórico. 2) Distribuir alternando pilares e tipos. 3) Propor um tema por item.
  > Para quando: Para no ponto de aprovação da agenda ou dos temas.
  > Pronto se: Pilares alternados; Nenhum dia com dois posts.
  > Grava no banco: Agenda (lista de itens).
  > Contexto: novo

### pA · Aprovar os temas da semana

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Temas dentro dos pilares da agência
  - Formato certo para cada dia
- **Anotações:**

  > Depois deste ponto, o sistema aplica o post de cada formato, com dono a agência.

## Anotações do processo

Toda semana, na rotina das 7h de segunda (sugestão). Os formatos e dias fixos (ex.: carrossel toda segunda, estático toda quinta, um formato mensal) vêm da Estratégia de conteúdo da marca da agência. Depois: Post carrossel, Post estático e Story, e então Publicar e registrar. Specs: conversa de 18/12, ARQUITETURA §12 e Exemplo A.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia toda semana. Agora isso está em Fluxos ou em Rotinas e gatilhos.
