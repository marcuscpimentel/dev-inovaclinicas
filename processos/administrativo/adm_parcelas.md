# Conferência mensal das parcelas

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `adm_parcelas`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:00:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Confere quais parcelas foram pagas e fecha o mês. Só dinheiro, pago ou não pago; não olha entregas.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Conferir as parcelas pagas do mês

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > No banco: marca as pagas, com a data, e lista as que faltam.

- **Entrega:**
  - parcelas pendentes (chave: parcelas_pendentes, tipo: lista)

### t2 · Rascunhar as cobranças das pendentes

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Uma mensagem cordial por cliente, com a parcela e o prazo.

- **Recebe:**
  - parcelas pendentes (chave: parcelas_pendentes, de: etapa, valor: t1.parcelas_pendentes)
- **Skills:**
  - Mensagem de cobrança · a criar: Rascunhar a cobrança cordial de uma parcela em atraso.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_leve'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Mensagem de cobrança (a criar)
  > Objetivo: Rascunhar a cobrança cordial de uma parcela em atraso.
  > Papel: Redator financeiro.
  > Lê do banco: Parcelas pendentes e contato.
  > Pode: Rascunhar mensagens.
  > Não pode: Enviar; ameaçar; cobrar parcela já paga.
  > Roteiro: 1) Ler a parcela. 2) Escrever com valor, prazo e tom cordial.
  > Para quando: Para no ponto 'Aprovar as cobranças'.
  > Pronto se: Só parcelas em atraso; Tom cordial.
  > Grava no banco: Rascunhos de cobrança.
  > Contexto: novo

### pA · Aprovar as cobranças

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Só parcelas realmente em atraso
  - Tom cordial

### t3 · Enviar as cobranças e fechar o mês

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Você envia; o resumo do mês fica registrado.


## Anotações do processo

Todo mês, até o dia 5. Antes: as medições do mês. Specs: protótipo; D-041 (o sistema só controla se a parcela foi paga).

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo repetia todo mês. Agora isso está em Fluxos ou em Rotinas e gatilhos.
