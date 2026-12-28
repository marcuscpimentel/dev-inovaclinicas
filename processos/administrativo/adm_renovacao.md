# Renovação ou saída do contrato

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `adm_renovacao`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:00:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Decidir renovar (com reajuste manual), pausar ou finalizar o contrato perto do fim da vigência.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Resumir o contrato

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Previsto e entregue, pagamentos em dia, extras e pedidos do cliente no período.

- **Skills:**
  - Resumo de contrato · a criar: Resumir um contrato perto do fim para decidir a renovação.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Resumo de contrato (a criar)
  > Objetivo: Resumir um contrato perto do fim para decidir a renovação.
  > Papel: Analista de contrato.
  > Lê do banco: Contrato, entregáveis, parcelas, pedidos do cliente.
  > Pode: Resumir.
  > Não pode: Decidir a renovação.
  > Roteiro: 1) Ler o contrato. 2) Comparar previsto e entregue. 3) Ver pagamentos e extras.
  > Pronto se: Resumo de uma página.
  > Grava no banco: Resumo.
  > Contexto: novo

### t2 · Conversar com o cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Se ele quer continuar, mudar o pacote, pausar ou sair.


### pA · Decidir: renovar, pausar ou finalizar

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1, t2
- **Itens a conferir:**
  - Reajuste definido, se renovar
  - Decisão registrada com o motivo

### t3 · Registrar a decisão no contrato

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Na renovação, o pacote novo começa antes de o antigo terminar.


## Anotações do processo

O sistema avisa 30 dias antes do fim da vigência. Reajuste e renovação são manuais (D-041). Na renovação, 'Encerrar pacote antigo' só termina depois que o pacote novo começa (início → término, ARQUITETURA §4).

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Contrato perto do fim (30 dias). Agora isso está em Fluxos ou em Rotinas e gatilhos.
