# Passar tarefa do manual para a IA

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mel_manual_para_ia`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:10:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Olha o histórico de uma tarefa manual estável e propõe mudar o modo padrão dela para IA.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Olhar o histórico da tarefa

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Quantas vezes rodou, reprovações, tempo gasto e o que ela produz.

- **Entrega:**
  - histórico da tarefa (chave: historico_da_tarefa, tipo: texto)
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

### t2 · Propor a mudança para IA

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Instruções para a IA, saída esperada e a skill que ela usaria.

- **Recebe:**
  - histórico da tarefa (chave: historico_da_tarefa, de: etapa, valor: t1.historico_da_tarefa)
- **Skills:**
  - Automação de tarefa · a criar: Propor passar uma tarefa manual para IA.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Automação de tarefa (a criar)
  > Objetivo: Propor passar uma tarefa manual para IA.
  > Papel: Analista de automação.
  > Lê do banco: Histórico da tarefa.
  > Pode: Propor instruções, saída e skill.
  > Não pode: Mudar o modo sozinho.
  > Roteiro: 1) Ler o histórico. 2) Escrever instruções e saída esperada.
  > Para quando: Para no ponto 'Aprovar a mudança'.
  > Pronto se: Instruções claras.
  > Grava no banco: Proposta de mudança.
  > Contexto: novo

### pA · Aprovar a mudança

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Tarefa estável e repetitiva
  - Instruções e saída esperada claras

### t3 · Mudar o modo padrão no Modelo de Tarefa

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Vira uma versão nova do Modelo; o que já está rodando não muda.


## Anotações do processo

Também pode sair de uma proposta da Retrospectiva. Como processo é sugestão minha; specs: D-016, D-018.
