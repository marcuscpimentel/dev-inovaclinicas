# Oportunidades

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `est_oportunidades`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:20:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Olha o negócio como um todo e propõe algo concreto, ou nada. Olha para fora; o Planejamento olha o trabalho já assumido. Roda toda segunda, dentro da rotina das 7h.

- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Montar o quadro do negócio

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Resumo de uma página, a partir das consultas do sistema: indicadores do mês, atrasos, funil, falhas e carga da semana.

- **Entrega:**
  - quadro do negócio (chave: quadro_do_negocio, tipo: texto)
- **Skills:**
  - Quadro do negócio · a criar: Montar o quadro de uma página do negócio a partir das consultas do sistema.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Quadro do negócio (a criar)
  > Objetivo: Montar o quadro de uma página do negócio a partir das consultas do sistema.
  > Papel: Analista do negócio.
  > Lê do banco: Indicadores, atrasos, funil, falhas e carga.
  > Pode: Resumir.
  > Não pode: Propor ações (é a próxima etapa).
  > Roteiro: 1) Ler as consultas. 2) Resumir em uma página.
  > Pronto se: Uma página, com números.
  > Grava no banco: Quadro do negócio.
  > Contexto: novo

### t2 · Procurar oportunidades e propor

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Se achar uma oportunidade, transforma em algo concreto: um processo a aplicar, leads a prospectar, uma prioridade ou um ajuste. Às vezes não propõe nada.

- **Recebe:**
  - quadro do negócio (chave: quadro_do_negocio, de: etapa, valor: t1.quadro_do_negocio)
- **Entrega:**
  - propostas (chave: propostas, tipo: texto)
- **Skills:**
  - Oportunidades de negócio · a criar: Olhar o quadro e propor algo concreto, ou nada.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Oportunidades de negócio (a criar)
  > Objetivo: Olhar o quadro e propor algo concreto, ou nada.
  > Papel: Estrategista.
  > Lê do banco: Quadro do negócio.
  > Pode: Propor processo, tarefa, prioridade ou ajuste, com motivo.
  > Não pode: Aplicar nada sozinho.
  > Roteiro: 1) Ler o quadro. 2) Achar o que vale a pena. 3) Transformar em proposta concreta ou dizer que não há.
  > Para quando: Sempre para no ponto 'Avaliar oportunidades'.
  > Pronto se: Cada proposta com o motivo.
  > Grava no banco: Propostas (sugestão).
  > Contexto: novo

### pA · Avaliar oportunidades

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Aprovar, editar ou recusar cada proposta
  - Cada proposta vem com o motivo
- **Anotações:**

  > Só o que você aprovar entra na fila; o resto fica no histórico (D-050).

## Anotações do processo

Toda segunda, criado pelo Cron antes das 7h; as tarefas de IA rodam dentro da rotina das 7h, sem rotina própria (D-053). Também pode começar quando chega um lead novo. Depois: o que você aprovar, por exemplo um Acompanhamento de lead (categoria Comercial). Mudado pelo Claude em 19/12/2026: rotina deixada explícita: 'toda semana' é a rotina das 7h de segunda, sem rotina própria.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia toda semana. Agora isso está em Fluxos ou em Rotinas e gatilhos.
