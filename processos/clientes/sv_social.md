# Agenda mensal de conteúdos

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_social`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Organiza o mês de uma marca: data, tipo, pilar e formato de cada entregável, e aplica o post certo para cada um. Organiza processos (nível 1); não produz peça.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto
- **entrega_de:** t1
- **Memória:** lê a parte “memória da marca”; lê a parte “estratégia de conteúdo”
- **Blocos:** Agenda do mês

## Etapas (2)

### t1 · Planejar a agenda do mês

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Distribui os posts do mês pelos dias, alternando os assuntos da estratégia, sem repetir o que foi postado há pouco. Para cada item, diz a data, o assunto da estratégia, o pilar, o objetivo e o formato: é daqui que o post tira a direção estratégica. No MVP só post estático (carrossel e story ficam para depois). Sem métricas no MVP.

- **Recebe:**
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
  - estratégia de conteúdo (chave: estrategia_de_conteudo, de: context, valor: estrategia_de_conteudo)
- **Entrega:**
  - agenda do mês (data, assunto, pilar, objetivo e formato de cada item) (chave: agenda, tipo: lista)
- **Skills:**
  - Agenda de conteúdo · a criar: Distribuir os conteúdos do período por data, tipo e pilar.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "pilar", "grupo": "tabelas"}`
- **Anotações:**

  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): etapa nova. Quem produz a estratégia de conteúdo é o processo 'Estratégia de conteúdo de uma marca'.
  >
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

### pA · Aprovar a agenda

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Datas, tipos e pilares conferidos
  - Nenhum dia com dois posts
- **Anotações:**

  > Depois deste ponto, o sistema aplica um Post carrossel, Post estático ou Story para cada entregável do mês.

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): o Social media foi dividido (decisão sua de 18/12). Este virou a Agenda mensal, que roda todo mês até o dia 25 do mês anterior (antes começava depois da Preparação do serviço). Os passos antigos (t1 Reunir referências visuais, t2 Reunir referências de conteúdo, t3 Reunir as imagens que serão usadas, t4 Definir a identidade visual dos posts, t5 Transformar as referências de conteúdo em textos, t6 Montar imagens e textos nos posts, pA Aprovação do cliente em lote, t7 Ajustes finais e exportação, t8 Calendário de publicação e entrega dos arquivos) foram para Post carrossel, Post estático e Story, na trilha do Skill Lab; a aprovação do cliente em lote ficou como ponto em cada post.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia todo mês. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): lê a memória da marca e a estratégia de conteúdo; cada item traz data, assunto e formato; no MVP só post estático (ata 13); fecha a pendência “agenda do mês” de 23/12.

Fase 1 concluída em 29/12/2026.
