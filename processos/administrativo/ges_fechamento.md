# Fechamento do dia

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ges_fechamento`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** O que ficou feito, o que ficou aberto e o que vai para amanhã. Só fecha o dia: as decisões ficam para o Scrum.

- **Resultados possíveis:** pronto

## Etapas (2)

### t1 · Montar o resumo do dia

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Dentro da rotina das 19h: feito, aberto e o que vai para amanhã, a partir dos estados no banco.

- **Entrega:**
  - resumo do dia (chave: resumo_do_dia, tipo: data)
- **Skills:**
  - Resumo do dia · a criar: Resumir o que foi feito, o que ficou aberto e o que vai para amanhã.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Resumo do dia (a criar)
  > Objetivo: Resumir o que foi feito, o que ficou aberto e o que vai para amanhã.
  > Papel: Secretário do dia.
  > Lê do banco: Estados do dia no banco.
  > Pode: Resumir.
  > Não pode: Decidir.
  > Roteiro: 1) Ler os estados. 2) Separar feito, aberto e amanhã.
  > Pronto se: Curto.
  > Grava no banco: Resumo do dia.
  > Contexto: novo

### t2 · Conferir o que vai para amanhã

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Leitura rápida; o que precisar de decisão fica para o Scrum de amanhã.


## Anotações do processo

Sem ponto de ancoragem de propósito: decisão é no Scrum. A página não tem a opção 'todo dia', por isso ficou como acontecimento. Depois: Scrum diário do dia seguinte. O conteúdo é sugestão minha (specs: especificação §8.3, D-008).

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Todo dia, às 19h. Agora isso está em Fluxos ou em Rotinas e gatilhos.
