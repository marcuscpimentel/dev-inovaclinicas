# Identidade visual: pesquisa e direções

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_iv`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Referências de cor e estilo e 2 ou 3 direções, até a direção escolhida. Usa o questionário da Preparação, sem repetir.

- **Recebe:**
  - questionário do serviço (chave: questionario_do_servico, obrigatoria: sim, tipo: texto)
- **Resultados possíveis:** pronto
- **Memória:** lê a parte “memória da marca”
- **Blocos:** Identidade visual, Serviços do cliente (antigo)

## Etapas (3)

### t2 · Referências de cores e de estilo geral

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > A IA ajuda a interpretar branding e paleta.

- **Recebe:**
  - questionário do serviço (chave: questionario_do_servico, de: recebe, valor: questionario_do_servico)
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
- **Skills:**
  - Pesquisa de referências visuais · a criar: Juntar referências de cor e estilo a partir do briefing.
- **Anotações:**

  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): o 'Questionário completo' (t1) saiu porque repetia o da Preparação do serviço.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Pesquisa de referências visuais (a criar)
  > Objetivo: Juntar referências de cor e estilo a partir do briefing.
  > Papel: Pesquisador visual da identidade.
  > Lê do banco: Questionário do serviço, ficha.
  > Pode: Buscar e organizar referências com o porquê de cada uma.
  > Não pode: Escolher a direção; copiar marca de outro.
  > Roteiro: 1) Ler o briefing. 2) Buscar referências. 3) Agrupar por estilo com o porquê.
  > Para quando: Briefing vago: para e avisa.
  > Pronto se: Quadro com 2 ou 3 grupos de estilo.
  > Grava no banco: Link do quadro de referências.
  > Contexto: novo

### t3 · Preparar 2 ou 3 direções

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Skills:**
  - Direções de identidade (guia) · a criar: Roteiro para preparar 2 ou 3 direções de identidade.
- **Anotações:**

  > Ideia acrescentada pelo Claude no rascunho. No rascunho original: "Apresentar 2 ou 3 direções antes de desenvolver uma".
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Direções de identidade (guia) (a criar)
  > Objetivo: Roteiro para preparar 2 ou 3 direções de identidade.
  > Papel: Guia para você.
  > Lê do banco: Referências e briefing.
  > Roteiro: 1) Escolher 2 ou 3 caminhos diferentes. 2) Uma prancha por direção. 3) Explicar o porquê de cada uma.
  > Pronto se: Direções diferentes entre si.
  > Grava no banco: Pranchas das direções.

### pA · Direção escolhida

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - Uma das 2 ou 3 direções escolhida
- **Anotações:**

  > Ideia acrescentada pelo Claude no rascunho.
  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): depois deste ponto, o resto (logo, variações, templates, manual e entrega) foi para 'Identidade visual: desenvolvimento e manual'.

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): dividido em dois. Este ficou com a pesquisa e as direções (t2, t3, pA); t4 a t8 foram para 'Identidade visual: desenvolvimento e manual'. Saiu o questionário (t1), que repetia o da Preparação.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Preparação do serviço (comum a todos) [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): recebe o questionário do serviço da Preparação (teste 5) e lê a memória da marca.

Fase 1 concluída em 29/12/2026.
