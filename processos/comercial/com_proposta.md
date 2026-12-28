# Montar proposta

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `com_proposta`
- **Setor:** Comercial
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:40:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Proposta de venda, com valores, a partir de um modelo de condições comerciais. Diferente da Proposta de parceria, que não tem dinheiro.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto

## Etapas (5)

### t1 · Escrever o título e o escopo

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Só dos serviços pedidos, sem valores no texto do escopo.

- **Skills:**
  - Texto de proposta · a criar: Escrever título e escopo da proposta de venda ou de parceria.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "ficha_da_marca", "momento": "antes", "obrigatoria": false, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "se_vazio": "seguir", "traz": "posicionamento"}`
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

### t2 · Escolher as condições e os valores

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Um modelo de condições comerciais (ex.: Social media contínuo, 50/50), ajustado caso a caso. Ao concluir, o sistema cria a proposta v1.


### pA · Revisar a proposta

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1, t2
- **Itens a conferir:**
  - Escopo fala só do que foi pedido
  - Valores e parcelas conferidos
  - Mostrar ao cliente só o total ou item a item

### t3 · Enviar a proposta ao cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)

### t4 · Registrar a resposta do cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Aceita, recusada ou pedido de ajuste (que vira uma versão nova da proposta).


## Anotações do processo

Antes: Acompanhamento de lead. Depois: quando a proposta é aceita, começa Revisar e ativar o contrato (acontecimento 'Proposta aceita'). Specs: protótipo e cenário S1; D-031.
