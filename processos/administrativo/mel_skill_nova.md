# Incorporar uma skill nova

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mel_skill_nova`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:10:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Instalar uma skill comprada ou criada, testar, cadastrar e ligar aos Modelos de Tarefa. Diferente da Retrospectiva, que melhora o que já existe.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Instalar a skill na pasta de skills do repositório

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Uma pasta por skill, com o SKILL.md.


### t2 · Rodar o teste da skill

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > O teste que vem com a skill, e uma comparação com pedir a mesma coisa de forma simples.

- **Skills:**
  - Teste de skill · a criar: Rodar o teste de uma skill e comparar com o pedido simples.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Teste de skill (a criar)
  > Objetivo: Rodar o teste de uma skill e comparar com o pedido simples.
  > Papel: Testador.
  > Lê do banco: Skill e o teste dela.
  > Pode: Rodar e comparar.
  > Não pode: Aprovar a skill.
  > Roteiro: 1) Rodar o teste. 2) Rodar o pedido simples. 3) Comparar.
  > Para quando: Para no ponto 'Aprovar a skill'.
  > Pronto se: Comparação lado a lado.
  > Grava no banco: Resultado do teste.
  > Contexto: novo

### pA · Aprovar a skill

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Teste passou
  - Melhora o resultado em relação a pedir de forma simples
- **Anotações:**

  > Regra da nota de skills: medir antes de manter.

### t3 · Cadastrar no sistema e ligar aos Modelos de Tarefa

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Nome, descrição e caminho no repositório; depois, as tarefas que vão usar a skill.


## Anotações do processo

Começa a cada skill ou pacote comprado (por exemplo, as 12 do Skill Lab). Processo sugerido por mim. Specs: D-032, D-050.
