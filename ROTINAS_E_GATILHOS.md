# Rotinas e gatilhos

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

## au_01

- **Tipo:** gatilho
- **Ligado:** sim
- **Começa:** processo Medição de entrega (`adm_medicao_entrega`)
- **evento:** registro_alterado
- **tabela:** medicao
- **filtro:** situação = pronta para fechar
- **Anotações:** Na versão anterior: 'Medição pronta para fechar'.

## au_02

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Fechamento da medição do pacote (`adm_medicao_pacote`)
- **quando:** 
- **recorrencia:** mes

## au_03

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Conferência mensal das parcelas (`adm_parcelas`)
- **quando:** 
- **recorrencia:** mes

## au_04

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Renovação ou saída do contrato (`adm_renovacao`)
- **quando:** de manhã
- **recorrencia:** dia
- **Anotações:** Na versão anterior era o acontecimento 'Contrato perto do fim (30 dias)'. No m-hbos, data que chega não é acontecimento: esta rotina roda todo dia e usa a consulta 'contratos_perto_do_fim' (esquema Contratos) para achar os que terminam em 30 dias.

## au_05

- **Tipo:** gatilho
- **Ligado:** sim
- **Começa:** processo Revisar e ativar o contrato (`com_contrato`)
- **evento:** registro_alterado
- **tabela:** proposta
- **filtro:** situação = aceita
- **Anotações:** Na versão anterior: 'Proposta aceita'.

## au_06

- **Tipo:** gatilho
- **Ligado:** sim
- **Começa:** processo Acompanhamento de lead (`com_lead`)
- **evento:** registro_criado
- **tabela:** lead
- **filtro:** 
- **Anotações:** Na versão anterior: 'Novo lead chegou'.

## au_07

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Prospecção semanal (`com_prospeccao`)
- **quando:** 
- **recorrencia:** semana

## au_08

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Oportunidades (`est_oportunidades`)
- **quando:** 
- **recorrencia:** semana

## au_09

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Planejamento e capacidade da agência (`est_planejamento`)
- **quando:** 
- **recorrencia:** semana

## au_10

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Fechamento do dia (`ges_fechamento`)
- **quando:** às 19h
- **recorrencia:** dia
- **Anotações:** Na versão anterior era o acontecimento 'Todo dia, às 19h'.

## au_11

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Scrum diário (`ges_scrum`)
- **quando:** antes das 7h
- **recorrencia:** dia
- **Anotações:** Na versão anterior era o acontecimento 'Todo dia, antes das 7h'.

## au_12

- **Tipo:** gatilho
- **Ligado:** sim
- **Começa:** processo Correção de tarefa que falhou (`mel_correcao_falha`)
- **evento:** etapa_falhou
- **tabela:** 
- **filtro:** 
- **Anotações:** Na versão anterior: 'Tarefa falhou'.

## au_13

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Retrospectiva (`mel_retrospectiva`)
- **quando:** 
- **recorrencia:** mes

## au_14

- **Tipo:** rotina
- **Ligado:** sim
- **Começa:** processo Responder mensagens do Instagram (`mkt_instagram`)
- **quando:** de manhã
- **recorrencia:** dia
- **Anotações:** Na versão anterior era o acontecimento 'Todo dia, de manhã'.

## au_16

- **Tipo:** rotina
- **Ligado:** não
- **Começa:** processo Resumo mensal de métricas (`op_metricas_mes`)
- **quando:** 
- **recorrencia:** mes
- **Anotações:** Desligado em 30/12/2026: métricas fora do MVP (decisão de 29/12 21h19). Volta junto com a ligação oficial da Meta.

## au_17

- **Tipo:** gatilho
- **Ligado:** sim
- **Começa:** receita Contrato (`rc_contrato`)
- **evento:** registro_alterado
- **tabela:** recebimento
- **filtro:** situação = recebido
- **Anotações:** Na versão anterior: 'Pagamento confirmado'. Mudado em 30/12/2026: aplica a receita “Contrato” no cliente do pagamento (Abrir o cliente no primeiro contrato e Onboarding a cada contrato), no lugar do fluxo de serviços.

## au_18

- **Tipo:** gatilho
- **Ligado:** não
- **Começa:** processo Publicar e registrar (`op_publicar`)
- **evento:** registro_alterado
- **tabela:** entregavel
- **filtro:** data prevista preenchida
- **Anotações:** Na versão anterior: 'Entregável ganhou data'. Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): desligado, porque agora o Publicar começa pelo fluxo Conteúdo do mês, depois do “aprovado”. Ligue de novo se quiser os dois.

## au_20

- **Tipo:** gatilho
- **Ligado:** sim
- **Começa:** processo Atualizar a memória da marca (`ent_registrar`)
- **evento:** processo_concluido
- **tabela:** 
- **filtro:** processo = Avaliação do cliente, com mudanças propostas, num bloco que não termina no Atualizar a memória da marca
- **Anotações:** Criado em 23/12/2026. Passa: marca = a marca do trabalho avaliado; mudanças = as mudanças propostas pela etapa “Propor mudanças na memória da marca”; origem = Avaliação do cliente, com o nome da peça e a data. Mudado em 30/12/2026: vale só para as avaliações de blocos que não terminam no Atualizar (ex.: Lego de post). Nos blocos de entrada, as propostas vão junto para o Atualizar do próprio bloco, para não rodar duas vezes.
