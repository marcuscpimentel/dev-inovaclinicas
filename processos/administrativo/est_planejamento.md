# Planejamento e capacidade da agência

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `est_planejamento`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:20:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Compara a carga das próximas semanas com o tempo disponível e propõe o que entra, o que espera e o que muda de prazo. Olha para dentro. Roda toda sexta, dentro da rotina das 19h.

- **Resultados possíveis:** pronto

## Etapas (5)

### t1 · Levantar a carga das próximas semanas

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Tarefas e prazos já assumidos, por semana, separando trabalho de cliente (prazo rígido) e interno (flexível).

- **Entrega:**
  - carga por semana (chave: carga_por_semana, tipo: texto)
- **Skills:**
  - Mapa de carga · a criar: Levantar a carga das próximas semanas.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Mapa de carga (a criar)
  > Objetivo: Levantar a carga das próximas semanas.
  > Papel: Analista de capacidade.
  > Lê do banco: Tarefas e prazos assumidos.
  > Pode: Somar por semana.
  > Não pode: Mudar prazos.
  > Roteiro: 1) Ler as tarefas. 2) Somar por semana, separando cliente e interno.
  > Pronto se: Carga por semana.
  > Grava no banco: Carga por semana.
  > Contexto: novo

### t2 · Informar o tempo disponível

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Quantas horas você tem por semana, folgas e compromissos fora do sistema.

- **Entrega:**
  - tempo disponível (chave: tempo_disponivel, tipo: texto)

### t3 · Propor o que entra, o que espera e o que muda de prazo

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Cada mudança com o motivo. Prazo externo rígido só muda se não houver outro jeito, e aí vem marcado.

- **Recebe:**
  - carga por semana (chave: carga_por_semana, de: etapa, valor: t1.carga_por_semana)
  - tempo disponível (chave: tempo_disponivel, de: etapa, valor: t2.tempo_disponivel)
- **Skills:**
  - Plano de capacidade · a criar: Propor o que entra, o que espera e o que muda de prazo.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Plano de capacidade (a criar)
  > Objetivo: Propor o que entra, o que espera e o que muda de prazo.
  > Papel: Planejador.
  > Lê do banco: Carga por semana e tempo disponível.
  > Pode: Propor mudanças com motivo.
  > Não pode: Mexer em prazo de cliente sem marcar.
  > Roteiro: 1) Comparar carga e tempo. 2) Propor ajustes com motivo.
  > Para quando: Para no ponto 'Aprovar o plano'.
  > Pronto se: Prazos de cliente respeitados ou marcados.
  > Grava no banco: Plano.
  > Contexto: novo

### pA · Aprovar o plano

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - Prazos de cliente respeitados
  - Cada mudança de prazo com o motivo

### t4 · Conferir os ajustes de prazo e prioridade

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O sistema grava cada mudança aprovada como ajuste no processo dela; aqui você confere.


## Anotações do processo

Ritmo e etapas são sugestão minha (D-041 item 5 diz só que planejamento e capacidade são processos). Deixei toda semana; pode ser todo mês. Mudado pelo Claude em 19/12/2026: rotina deixada explícita: 'toda semana' é a rotina das 19h de sexta, sem rotina própria (dia e horário são sugestão minha).

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia toda semana. Agora isso está em Fluxos ou em Rotinas e gatilhos.
