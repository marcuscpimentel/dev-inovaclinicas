# Ficha de cliente fictício

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_ficticio`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Uma persona de cliente para testar processos novos e produzir conteúdo de exemplo para o portfólio.

- **Resultados possíveis:** pronto

## Etapas (4)

### t1 · Definir o tipo de clínica e o objetivo do teste

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Que especialidade, que porte e qual processo você quer testar.


### t2 · Criar a persona e a ficha

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Nome fictício, especialidade, público, tom de voz e uma identidade básica.

- **Skills:**
  - Persona de cliente fictício · a criar: Criar uma clínica fictícia para testes.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Persona de cliente fictício (a criar)
  > Objetivo: Criar uma clínica fictícia para testes.
  > Papel: Criador de persona.
  > Lê do banco: Tipo de clínica e objetivo do teste.
  > Pode: Criar persona e ficha.
  > Não pode: Usar nome de clínica real.
  > Roteiro: 1) Ler o pedido. 2) Criar a persona. 3) Montar a ficha.
  > Para quando: Para no ponto 'Aprovar a ficha'.
  > Pronto se: Claramente fictícia.
  > Grava no banco: Ficha fictícia.
  > Contexto: novo

### pA · Aprovar a ficha

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Claramente fictícia, sem parecer uma clínica real
  - Serve para o teste que você quer

### t3 · Cadastrar como cliente fictício

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Com uma etiqueta que deixe claro que é fictício.


## Anotações do processo

Depois: testes de processos novos (Estruturar processo novo, na Melhoria contínua). Specs: D-017.
