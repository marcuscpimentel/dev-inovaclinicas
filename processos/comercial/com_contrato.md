# Revisar e ativar o contrato

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `com_contrato`
- **Setor:** Comercial
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:40:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** O contrato nasce em rascunho quando a proposta é aceita; você revisa, cadastra as parcelas e ativa.

- **Resultados possíveis:** pronto

## Etapas (5)

### t1 · Revisar o contrato em rascunho

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Itens, vigência e o que cada item prevê (pacote por período, entrega única ou nada).


### t2 · Cadastrar as parcelas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Descrição, valor e prazo de cada uma.


### pA · Aprovar o contrato

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1, t2
- **Itens a conferir:**
  - Itens e vigência conferidos
  - Parcelas somam o valor da proposta

### t3 · Enviar ao cliente e guardar o contrato assinado

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)

### t4 · Ativar o contrato

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > A partir daqui, as rotinas dos pacotes criam os entregáveis previstos.


## Anotações do processo

Antes: Montar proposta. Depois: Onboarding de cliente, quando a 1ª parcela é paga (acontecimento 'Pagamento confirmado'). Como processo é sugestão minha; specs: D-031 item 5, D-041.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Proposta aceita. Agora isso está em Fluxos ou em Rotinas e gatilhos.
