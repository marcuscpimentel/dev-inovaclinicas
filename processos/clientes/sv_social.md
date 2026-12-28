# Agenda mensal de conteúdos

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_social`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Organiza o mês de uma marca: data, tipo, pilar e formato de cada entregável, e aplica o post certo para cada um. Organiza processos (nível 1); não produz peça.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto
- **entrega_de:** t1

## Etapas (2)

### t1 · Planejar a agenda do mês

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Distribui os entregáveis previstos do mês pelos dias, alternando pilares e tipos, sem repetir o que foi postado há pouco.

- **Entrega:**
  - agenda do mês (acrescentado: sim, chave: agenda, tipo: lista)
- **Skills:**
  - Agenda de conteúdo · a criar: Distribuir os conteúdos do período por data, tipo e pilar.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "pilar", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "estrategia_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "est_estrategia_conteudo", "se_vazio": "esperar", "traz": "estratégia de conteúdo"}`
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
