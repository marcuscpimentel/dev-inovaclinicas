# Fechamento da medição do pacote

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `adm_medicao_pacote`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:00:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Contrato com recorrência: previsto, entregue e extras do período, e você decide cada diferença. Diferente da Medição de entrega, que é de contrato sem recorrência.

- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Resumir o período e sugerir o destino de cada diferença

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Previsto, entregue e extras por tipo de entregável. A preferência padrão do contrato só pré-preenche a sugestão.

- **Skills:**
  - Fechamento de medição · a criar: Resumir previsto, entregue e extras do período e sugerir o destino de cada diferença.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Fechamento de medição (a criar)
  > Objetivo: Resumir previsto, entregue e extras do período e sugerir o destino de cada diferença.
  > Papel: Analista de pacote.
  > Lê do banco: Previsão do contrato, entregáveis do período.
  > Pode: Calcular e sugerir.
  > Não pode: Decidir a diferença.
  > Roteiro: 1) Contar previsto e entregue por tipo. 2) Listar extras e motivos. 3) Sugerir destino (preferência do contrato).
  > Para quando: Para no ponto 'Decidir cada diferença'.
  > Pronto se: Contas batendo.
  > Grava no banco: Resumo do período.
  > Contexto: novo

### pA · Decidir cada diferença

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Cada diferença decidida: passa para o próximo período, perde, compensa com extra, cobra ou outra
  - Toda decisão com justificativa

### t2 · Fechar a medição

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O sistema aplica as consequências: o que passa entra no próximo período e o extra cobrado vira parcela.


## Anotações do processo

No fim de cada período do pacote (deixei todo mês). Antes: as entregas do mês. Depois: Conferência mensal das parcelas. Pelas specs (D-049), o ideal é ele só terminar depois que a produção do mês termina (término → término); a página só usa término → término para segurar o fim, e não para começar, por isso não liguei. Specs: D-038 item 6, D-043.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia todo mês. Agora isso está em Fluxos ou em Rotinas e gatilhos.
