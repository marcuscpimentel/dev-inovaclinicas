# Resumo mensal de métricas

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_metricas_mes`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Junta as métricas do mês de uma marca e propõe próximos passos para a agenda seguinte.

- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Registrar as métricas das publicações do mês

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Curtidas, comentários e salvos, todas opcionais. À mão por enquanto.

- **Conexões:**
  - `{"acoes": [], "conexao": "instagram", "grupo": "api"}`
- **Anotações:**

  > Ferramenta na versão anterior: Instagram

### t2 · Resumir o mês e propor próximos passos

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > O que funcionou por tipo, pilar e formato, e o que mudar na próxima agenda.

- **Skills:**
  - Análise de métricas · a criar: Resumir o mês por tipo, pilar e formato e propor próximos passos.
- **Contexto:** novo
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Análise de métricas (a criar)
  > Objetivo: Resumir o mês por tipo, pilar e formato e propor próximos passos.
  > Papel: Analista de conteúdo.
  > Lê do banco: Métricas registradas e publicações do mês.
  > Pode: Comparar e propor.
  > Não pode: Inventar métrica que não foi registrada.
  > Roteiro: 1) Ler as métricas. 2) Comparar por tipo, pilar e formato. 3) Propor 2 ou 3 próximos passos com motivo.
  > Para quando: Métrica faltando: marca como falta, não estima.
  > Pronto se: Cada proposta com o motivo.
  > Grava no banco: Resumo e propostas.
  > Contexto: novo

### pA · Aprovar os próximos passos

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Cada proposta vem com o motivo

## Anotações do processo

Antes: as publicações do mês. Depois: a Agenda mensal do mês seguinte.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia todo mês. Agora isso está em Fluxos ou em Rotinas e gatilhos.
