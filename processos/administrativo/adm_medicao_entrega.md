# Medição de entrega

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `adm_medicao_entrega`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:00:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Contrato sem recorrência: fecha quando as entregas esperadas acontecem, e a parcela ligada ganha o prazo.

- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Conferir as entregas esperadas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Todas entregues (medição total) ou as combinadas (parcial).


### pA · Fechar a medição

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Entregas esperadas conferidas
  - Prazo da parcela ligada conferido (você pode mudar)

### t2 · Avisar o cliente da parcela

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Valor e prazo da parcela que a medição liberou.


## Anotações do processo

Começa quando o sistema avisa que as entregas esperadas aconteceram. Antes: as entregas do serviço (ex.: logo entregue). Depois: Conferência mensal das parcelas. Specs: D-043, especificação §5.2.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Medição pronta para fechar. Agora isso está em Fluxos ou em Rotinas e gatilhos.
