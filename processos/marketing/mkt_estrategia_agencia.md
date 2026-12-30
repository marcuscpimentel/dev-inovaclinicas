# Estratégia de marketing da agência

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_estrategia_agencia`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** O que a InovaClínicas vende, para quem, por quais canais, quais padrões de post e a mistura entre portfólio, dicas, bastidores e depoimentos. Revista a cada 3 meses no começo; o Calendário avisa quando precisa antes. Sem entrevista com cliente.

- **Resultados possíveis:** pronto
- **entrega_de:** pA
- **Memória:** grava a parte “estratégia de marketing (da InovaClínicas)”; lê a parte “memória da marca”; lê a parte “estratégia de marketing”
- **Blocos:** Estratégia da agência

## Etapas (5)

### t1 · Levantar o negócio

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Leia a memória da marca da InovaClínicas, a estratégia anterior, o histórico de posts e de casos e o que mudou nos serviços. Público de partida: donos de clínica e profissionais de saúde que atendem sozinhos, de todas as especialidades.

- **Recebe:**
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
  - estratégia de marketing (chave: estrategia_de_marketing, de: context, valor: estrategia_de_marketing)
- **Entrega:**
  - quadro do negócio (chave: quadro_do_negocio, tipo: texto_longo)

### t2 · Propor a estratégia

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Uma estratégia de verdade, com decisões e o porquê de cada uma, não um formulário: o que vender, para quem, por quais canais, quais padrões de post e a mistura entre portfólio, dicas, bastidores e depoimentos. Quando é revisão, diga o que muda e por quê. Marque cada informação como decisão, hipótese ou pendência.

- **Recebe:**
  - quadro do negócio (chave: quadro_do_negocio, de: etapa, valor: t1.quadro_do_negocio)
- **Entrega:**
  - estratégia proposta (chave: estrategia_proposta, tipo: texto_longo)

### t3 · Conversar e decidir

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Só quando precisa, para fechar o que é seu.

- **Entrega:**
  - notas da conversa (chave: notas, tipo: texto_longo)

### pA · Aprovar a estratégia

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Aprove a estratégia. Se reprovar, escolha de onde recomeça.

- **Confere as etapas:** t2
- **Entrega:**
  - estratégia aprovada (chave: estrategia_aprovada, tipo: texto_longo)

### t4 · Gravar na memória estratégica

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Grava a estratégia aprovada na parte “estratégia de marketing” da memória estratégica da InovaClínicas, logo depois do ponto.

- **Recebe:**
  - estratégia aprovada (chave: estrategia_aprovada, de: etapa, valor: pA.estrategia_aprovada)
- **Entrega:**
  - estratégia gravada (chave: estrategia_de_marketing, tipo: texto_longo)
- **Função:** gravar
- **Efeitos:**
  - `{"faz": "gravar_context", "parte": "estrategia_de_marketing", "valor": "estrategia_aprovada"}`

## Anotações do processo

Ata 20, 21, 23, 87, 9, 25. [Pendência] Ata 15: a primeira definição dos padrões é sua e fica para mais à frente.

Fase 1 concluída em 29/12/2026.
