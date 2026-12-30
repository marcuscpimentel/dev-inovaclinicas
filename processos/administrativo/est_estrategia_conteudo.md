# Estratégia de conteúdo da marca

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `est_estrategia_conteudo`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:20:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Define sobre o que a marca vai falar nas redes, em que formatos e como revezar ao longo do mês. É trabalho interno: o cliente só dá informação na conversa consultiva e não aprova a estratégia. Grava a estratégia aprovada na memória estratégica. Não produz posts.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
  - quem responde (chave: quem_responde, obrigatoria: não, tipo: opcao)
- **Resultados possíveis:** pronto
- **entrega_de:** pA
- **Memória:** grava a parte “estratégia de conteúdo (do cliente)”; lê a parte “memória da marca”
- **Blocos:** Estratégia de conteúdo

## Etapas (5)

### t1 · Levantar a marca e o que já foi feito

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Posicionamento, público e tom de voz, lidos na memória da marca, mais as publicações recentes, se houver.

- **Recebe:**
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
- **Entrega:**
  - resumo da marca (acrescentado: sim, chave: resumo_da_marca, tipo: texto)
- **Skills:**
  - Resumo de marca · a criar: Resumir a marca e o que já foi postado para a estratégia de conteúdo.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Resumo de marca (a criar)
  > Objetivo: Resumir a marca e o que já foi postado para a estratégia de conteúdo.
  > Papel: Analista de marca.
  > Lê do banco: Ficha da marca, publicações recentes.
  > Pode: Resumir.
  > Não pode: Propor estratégia (é a próxima etapa).
  > Roteiro: 1) Ler a ficha. 2) Ver o que já foi postado. 3) Resumir em uma página.
  > Para quando: Ficha vazia: para (o sistema indica o Onboarding).
  > Pronto se: Resumo de uma página.
  > Grava no banco: Resumo da marca.
  > Contexto: novo

### t2 · Conversa consultiva com o cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Quem faz vem do cliente:** `quem_responde`
- **Instruções:**

  > O que a marca quer passar, objetivos nas redes, temas que quer e que não quer. Quem responde vem do cliente: no real, o cliente; no caso fictício, a IA, como a clínica, a partir da Ficha de cliente fictício.

- **Entrega:**
  - notas da conversa (acrescentado: sim, chave: notas_da_conversa, tipo: texto)

### t3 · Propor a estratégia de conteúdo

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Sobre o que a marca vai falar nas redes (de 3 a 5 assuntos principais), em que formatos (post, carrossel, story…) e como revezar tudo ao longo do mês. Um exemplo de post para cada assunto.

- **Recebe:**
  - resumo da marca (chave: resumo_da_marca, de: etapa, valor: t1.resumo_da_marca)
  - notas da conversa (chave: notas_da_conversa, de: etapa, valor: t2.notas_da_conversa)
- **Entrega:**
  - estratégia de conteúdo (chave: estrategia_de_conteudo, tipo: texto_longo)
- **Skills:**
  - Tipos e pilares de conteúdo · a criar: Propor tipos de conteúdo e pilares de uma marca.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **Anotações:**

  > Mudado em 23/12/2026: junta as antigas “Propor tipos de conteúdo e pilares” e “Definir as regras de alternância”, em linguagem simples.
  >
  > Rascunhos de Skill que estavam nelas:
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Tipos e pilares de conteúdo (a criar)
  > Objetivo: Propor tipos de conteúdo e pilares de uma marca.
  > Papel: Estrategista de conteúdo.
  > Lê do banco: Resumo da marca e notas da conversa.
  > Pode: Propor poucos tipos e pilares com exemplo.
  > Não pode: Definir regras de alternância.
  > Roteiro: 1) Ler resumo e conversa. 2) Propor 3 a 5 pilares. 3) Propor tipos com um exemplo cada.
  > Para quando: Para no ponto 'Aprovar tipos e pilares'.
  > Pronto se: Cada pilar com um exemplo.
  > Grava no banco: Tipos e pilares.
  > Contexto: novo
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Regras de alternância (a criar)
  > Objetivo: Definir as regras de alternância e a proporção por pilar.
  > Papel: Estrategista de conteúdo.
  > Lê do banco: Tipos e pilares aprovados.
  > Pode: Propor regras simples.
  > Não pode: Mudar os pilares aprovados.
  > Roteiro: 1) Ler os pilares. 2) Propor regras e proporções.
  > Para quando: Para no ponto 'Aprovar as regras'.
  > Pronto se: Regras simples de seguir.
  > Grava no banco: Regras.
  > Contexto: continua

### pA · Conferir a estratégia

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Confira a estratégia. Se reprovar, escolha de onde recomeça.

- **Confere as etapas:** t3
- **Itens a conferir:**
  - Tem a cara da marca
  - Está clara e fácil de seguir na agenda do mês
- **Entrega:**
  - estratégia aprovada (chave: estrategia_aprovada, tipo: texto_longo)
- **Anotações:**

  > Mudado em 23/12/2026: era “Aprovar tipos e pilares” e “Aprovar as regras”. A aprovação do cliente saiu daqui: agora é a Avaliação do cliente, no fluxo Estratégia de conteúdo.

### t4 · Gravar na memória estratégica

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Grava a estratégia aprovada na parte “estratégia de conteúdo” da memória estratégica, logo depois do ponto.

- **Recebe:**
  - estratégia aprovada (chave: estrategia_aprovada, de: etapa, valor: pA.estrategia_aprovada)
- **Entrega:**
  - estratégia gravada (chave: estrategia_de_conteudo, tipo: texto_longo)
- **Função:** gravar
- **Efeitos:**
  - `{"faz": "gravar_context", "parte": "estrategia_de_conteudo", "valor": "estrategia_aprovada"}`

## Anotações do processo

Antes: Preparação do serviço (cliente de social media) ou a marca da própria agência. Depois: Agenda mensal de conteúdos, que aponta para este processo quando falta a estratégia. O dono pode ser um cliente ou a agência; ficou na área Administrativo porque a página não tem área Estratégico (ok do Marcus, 19/12).

Mudado em 23/12/2026: o processo termina na estratégia conferida por você. Depois vem a Avaliação do cliente; aprovada, a estratégia é registrada na ficha da marca (processo “Registrar a estratégia na ficha da marca”).

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): a estratégia não passa pela aprovação do cliente; termina no ponto “Conferir a estratégia” e grava na memória estratégica no próprio processo (decisão de 29/12 22h07); quem responde a conversa vem do cliente (decisão de 29/12 21h21).

Fase 1 concluída em 29/12/2026.
