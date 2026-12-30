# Calendário de marketing do mês seguinte

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_calendario`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Roda no começo de cada mês, para o mês seguinte, para dar tempo de produzir os casos.

- **Resultados possíveis:** pronto
- **entrega_de:** pA
- **Memória:** lê a parte “memória da marca”; lê a parte “estratégia de marketing”
- **Blocos:** Calendário do mês

## Etapas (4)

### t1 · Analisar o mês que passou

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Conclusões, não tabela: o que foi postado, de quais casos e nichos, o equilíbrio entre serviços e o que ficou repetido. Proponha mudar padrões quando fizer sentido. Sem resultados de métricas no MVP; eles entram quando as métricas voltarem.

- **Recebe:**
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
  - estratégia de marketing (chave: estrategia_de_marketing, de: context, valor: estrategia_de_marketing)
- **Entrega:**
  - análise do mês (chave: analise, tipo: texto_longo)

### t2 · Montar o calendário

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Distribua os padrões pelas semanas, alternando serviços e nichos, encaixando as datas do mês (feriados e datas da saúde, como Outubro Rosa) e dizendo de onde vem cada post (caso que já existe ou caso novo). Puxe do acervo o pouco ou nunca usado. Cada post leva o assunto, o objetivo e o padrão: é daqui que o post tira a direção estratégica.

- **Recebe:**
  - análise (chave: analise, de: etapa, valor: t1.analise)
  - estratégia de marketing (chave: estrategia_de_marketing, de: context, valor: estrategia_de_marketing)
- **Entrega:**
  - calendário do mês (chave: calendario, tipo: lista)

### t3 · Definir os casos novos

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Para cada caso novo: o perfil da clínica fictícia, variado pelo histórico (nicho, cidade, estilo), e quais serviços, em que ordem, conferindo se dá tempo até a data dos posts.

- **Recebe:**
  - calendário (chave: calendario, de: etapa, valor: t2.calendario)
- **Entrega:**
  - casos novos (perfil e serviços) (chave: casos_novos, tipo: lista)

### pA · Aprovar o calendário

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Aprove o calendário, os casos novos e as mudanças de padrão (ata 14).

- **Confere as etapas:** t2, t3
- **Entrega:**
  - calendário aprovado (chave: calendario_aprovado, tipo: lista)

## Anotações do processo

Ata 26, 27, 31, 89, 90; decisão de 29/12 21h19 (sem métricas). Lê a memória da marca e a estratégia de marketing da InovaClínicas, os padrões, o histórico de posts, os casos, as clínicas fictícias, as datas do mês e o acervo. [Pendência] Ata 30 (detalhar) e ata 15 (padrões), para mais à frente.

Fase 1 concluída em 29/12/2026.
