# Proposta de parceria

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `com_parceria`
- **Setor:** Comercial
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:40:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Parecida com a de venda, mas sem dinheiro, no funil Parcerias. Ao fechar, o contato vira cliente com a etiqueta parceiro, sem parcelas.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Escrever a proposta de parceria

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > O que cada lado entrega e ganha, e por quanto tempo.

- **Skills:**
  - Texto de proposta · a criar: Escrever título e escopo da proposta de venda ou de parceria.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Texto de proposta (a criar)
  > Objetivo: Escrever título e escopo da proposta de venda ou de parceria.
  > Papel: Redator de propostas.
  > Lê do banco: Serviços pedidos, ficha do cliente.
  > Pode: Escrever título e escopo.
  > Não pode: Pôr valores no escopo; incluir serviço não pedido.
  > Roteiro: 1) Ler o pedido. 2) Escrever o escopo por serviço. 3) Na parceria: o que cada lado entrega.
  > Para quando: Para no ponto 'Revisar a proposta'.
  > Pronto se: Só o que foi pedido; Sem valores no texto.
  > Grava no banco: Título e escopo.
  > Contexto: novo

### pA · Revisar a proposta

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Troca equilibrada para os dois lados
  - Prazo e entregas claros

### t2 · Enviar a proposta

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)

### t3 · Registrar a resposta

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Fechada: o contato vira cliente com a etiqueta parceiro, sem parcelas.


## Anotações do processo

Depois: Onboarding de cliente, aplicado à mão, porque na parceria não há pagamento para disparar o Onboarding. Specs: D-017, cenário S10.
