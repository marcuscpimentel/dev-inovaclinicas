# Ajuste do entendimento da marca

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_ajuste`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Faz as correções que o cliente pediu na validação do entendimento.

- **Recebe:**
  - pedido de mudança (chave: pedido, obrigatoria: sim, tipo: texto_longo)
  - versão anterior (chave: versao_anterior, obrigatoria: não, tipo: link)
- **Resultados possíveis:** pronto
- **entrega_de:** t1
- **Blocos:** Entrada com identidade, Entrada sem identidade

## Etapas (2)

### t1 · Ajustar o entendimento e a apresentação

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo: melhorar o entendimento com o retorno do cliente, sem perder o que já estava bom.
  >
  > 1. Leia o retorno inteiro e separe: o que o cliente confirmou, o que corrigiu, o que acrescentou e o que respondeu das perguntas em aberto.
  > 2. Mude só o que o retorno pede ou implica. O que foi confirmado, ou não foi contestado, fica como está: nada de reescrever por reescrever. Hipótese confirmada passa a [Informação do cliente].
  > 3. Se uma correção afeta outras partes (ex.: muda o público e, com isso, o tom), ajuste essas partes também e diga por quê.
  > 4. Atualize a apresentação do mesmo jeito.
  > 5. Entregue junto a lista do que mudou, do que foi confirmado e do que segue em aberto.

- **Recebe:**
  - pedido de mudança (chave: pedido, de: recebe, valor: pedido)
  - versão anterior (chave: versao_anterior, de: recebe, valor: versao_anterior)
- **Entrega:**
  - nova apresentação (chave: nova_versao, tipo: link)
  - entendimento da marca (chave: entendimento_da_marca, tipo: texto_longo)
  - o que mudou, o que foi confirmado e o que segue em aberto (chave: o_que_mudou, tipo: texto_longo)
- **Skills:**
  - Ajuste incremental com o retorno do cliente (descricao: PAPEL
Editor que melhora o entendimento com o retorno do cliente sem estragar o que já estava bom.

O QUE A SKILL PRECISA SABER
- Ler o retorno separando: confirmado, corrigido, acrescentado, respondido, ignorado.
- Mudar o mínimo necessário e seguir as consequências: uma correção de público pode mudar tom e direção visual; uma correção de palavra, não.
- Promover hipótese confirmada a [Informação do cliente], com a fonte "validação de [data]".
- Explicar cada mudança em uma linha, para você conferir rápido.

COMO RACIOCINA (ROTEIRO)
1. Classificar cada trecho do retorno.
2. Aplicar as correções e acréscimos.
3. Verificar o que cada correção afeta e ajustar em cadeia, explicando.
4. Atualizar a apresentação do mesmo jeito.
5. Montar a lista: o que mudou, o que foi confirmado, o que segue em aberto.

LÊ
O pedido de mudança, a versão anterior do entendimento e da apresentação.

ENTREGA E GRAVA
Entendimento e apresentação novos; a lista do que mudou, do que foi confirmado e do que segue em aberto.

PRONTO SE
- Tudo o que o cliente pediu foi feito.
- O que não foi contestado continua igual.
- Cada mudança em cadeia está explicada.

NÃO PODE
- Reescrever partes não contestadas.
- Aceitar um pedido que contradiz outra resposta do cliente sem apontar a contradição.

PARA QUANDO
Se o pedido do cliente contradiz o que ele disse antes, ou muda o escopo, para e leva para você.

ARQUIVOS DE APOIO A CRIAR
- Exemplo de ajuste bem feito, com a lista de mudanças.

COMO MELHORA
Erros de "mexeu no que não devia" apontados no ponto viram aprendizado da etapa.)
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}

### pA · Conferir o ajuste

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Tudo o que o cliente pediu foi feito
  - O que estava bom e não foi contestado continua igual
  - As mudanças em cadeia estão explicadas
- **Entrega:**
  - observações (chave: observacoes, tipo: texto_longo)

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.

Fase 1 concluída em 23/12/2026.
