# Retrospectiva

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mel_retrospectiva`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:10:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Lê as execuções do período e propõe mudanças nas skills e nos Modelos, com o motivo. Roda todo dia 1º, dentro da rotina das 19h.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Ler as execuções do período

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Falhas, reprovações nos pontos, tentativas e consumo por tarefa.

- **Entrega:**
  - resumo das execuções (chave: resumo_das_execucoes, tipo: texto)
- **Skills:**
  - Leitura de execuções · a criar: Ler as execuções de um período ou de uma tarefa.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Leitura de execuções (a criar)
  > Objetivo: Ler as execuções de um período ou de uma tarefa.
  > Papel: Analista de execuções.
  > Lê do banco: Execuções, falhas, reprovações, consumo.
  > Pode: Resumir padrões.
  > Não pode: Propor mudanças (é a próxima etapa).
  > Roteiro: 1) Ler as execuções. 2) Achar padrões com números.
  > Pronto se: Padrões com números.
  > Grava no banco: Resumo das execuções.
  > Contexto: novo

### t2 · Propor ajustes nas skills e nos Modelos

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Cada ajuste com o motivo e o texto novo.

- **Recebe:**
  - resumo das execuções (chave: resumo_das_execucoes, de: etapa, valor: t1.resumo_das_execucoes)
- **Skills:**
  - Melhoria de skills e Modelos · a criar: Propor ajustes nas skills e nos Modelos com motivo e texto novo.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Melhoria de skills e Modelos (a criar)
  > Objetivo: Propor ajustes nas skills e nos Modelos com motivo e texto novo.
  > Papel: Melhorador.
  > Lê do banco: Resumo das execuções, skills atuais.
  > Pode: Propor texto novo.
  > Não pode: Mudar skill sem aprovação.
  > Roteiro: 1) Ler o resumo. 2) Propor cada ajuste com motivo e texto.
  > Para quando: Sempre para no ponto 'Aprovar melhorias'.
  > Pronto se: Cada ajuste com motivo.
  > Grava no banco: Propostas de ajuste.
  > Contexto: novo

### pA · Aprovar melhorias

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Cada mudança com o motivo e o texto novo
  - Mudança de skill só com a sua aprovação
- **Anotações:**

  > Mudança de skill sempre passa por você (D-050).

### t3 · Aplicar o aprovado

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Commit na pasta de skills ou versão nova do Modelo. O que já está rodando não muda (Q-088).


## Anotações do processo

Todo dia 1º, depois do fechamento mensal de indicadores; as tarefas de IA rodam dentro da rotina das 19h, sem rotina própria (D-053). Specs: ARQUITETURA §10 e Exemplo H.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia todo mês. Agora isso está em Fluxos ou em Rotinas e gatilhos.
