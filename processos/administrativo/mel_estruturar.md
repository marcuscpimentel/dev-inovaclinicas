# Estruturar processo novo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mel_estruturar`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:10:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Desenhar um Modelo de Processo novo a partir de um objetivo, testar e guardar na biblioteca. Fica no backlog, sem data.

- **Resultados possíveis:** pronto

## Etapas (6)

### t1 · Descrever o objetivo do processo

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O que ele produz, para quem e o que vem antes e depois.

- **Entrega:**
  - objetivo (acrescentado: sim, chave: objetivo, tipo: texto)

### t2 · Rascunhar o Modelo de Processo

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Etapas, pontos e ligações. Processos parecidos mas diferentes ficam separados, com antes e depois explícitos; vários menores em vez de um grande.

- **Recebe:**
  - objetivo (chave: objetivo, de: etapa, valor: t1.objetivo)
- **Skills:**
  - Desenho de processo · a criar: Rascunhar um Modelo de Processo com as regras do Marcus.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Desenho de processo (a criar)
  > Objetivo: Rascunhar um Modelo de Processo com as regras do Marcus.
  > Papel: Desenhista de processos.
  > Lê do banco: Objetivo do processo.
  > Pode: Propor etapas, pontos e ligações.
  > Não pode: Pôr decisão no meio de etapa.
  > Roteiro: 1) Ler o objetivo. 2) Separar parecidos, deixar antes e depois explícitos. 3) Preferir vários menores.
  > Para quando: Para no ponto 'Aprovar o rascunho'.
  > Pronto se: Decisões só nos pontos.
  > Grava no banco: Rascunho do Modelo.
  > Contexto: novo

### pA · Aprovar o rascunho

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Uma decisão sua só nos pontos, nunca no meio de uma etapa
  - Antes e depois explícitos

### t3 · Testar com um cliente fictício

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Aplicar o processo na Ficha de cliente fictício e ver onde trava.


### pB · Aprovar para a biblioteca

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - Teste sem travas
  - Ajustes do teste aplicados

### t4 · Salvar na biblioteca

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)

## Anotações do processo

Specs: protótipo e cenário S5. O teste com cliente fictício é sugestão minha.
