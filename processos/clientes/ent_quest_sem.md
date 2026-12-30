# Questionário da marca (sem identidade visual)

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_quest_sem`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Para quem ainda não tem identidade: as perguntas da marca e, se quiser, exemplos de coisas de que gosta.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - marca (chave: marca, obrigatoria: sim, tipo: referencia)
  - quem responde (chave: quem_responde, obrigatoria: não, tipo: opcao)
- **Resultados possíveis:** pronto
- **entrega_de:** t3
- **Blocos:** Entrada sem identidade

## Etapas (3)

### t1 · Separar o link do questionário

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O questionário é um site da agência, feito por você (pendência no Buffer: “Criar os sites dos questionários da marca”). Aqui você só separa o link certo para este cliente. Só no cliente real; no fictício esta etapa é dispensada.

- **Entrega:**
  - link do questionário (chave: link_do_questionario, tipo: link)
- **Anotações:**

  > Mudado em 23/12/2026: antes o agente montava um questionário para cada cliente. O conteúdo das perguntas foi para a pendência no Buffer.

### t2 · Enviar ao cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Manda o link com uma mensagem curta: por que isso importa para o trabalho dele e quanto tempo leva. Só no cliente real; no fictício esta etapa é dispensada.

- **Recebe:**
  - link do questionário (chave: link_do_questionario, de: etapa, valor: t1.link_do_questionario)
- **Entrega:**
  - enviado em (chave: enviado_em, tipo: data)

### t3 · Receber as respostas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Quem faz vem do cliente:** `quem_responde`
- **Instruções:**

  > Acompanha até o cliente responder. Sem resposta em 3 dias, manda um lembrete gentil. Quem responde vem do cliente. No real, o cliente, como hoje. No caso fictício, a IA responde como a dona da clínica, a partir da Ficha de cliente fictício, com respostas coerentes com a persona e com a mesma profundidade de um cliente real. Na InovaClínicas, quem responde é você.

- **Entrega:**
  - respostas (chave: respostas, tipo: json)
  - exemplos de que gosta (chave: exemplos, tipo: lista)
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "resposta_formulario", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "respostas_do_contato", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "cliente", "origem": "do_processo", "valor": "{{recebe.cliente}}"}], "se_vazio": "esperar"}`
- **depois_de_dias:** `1`

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.

Mudado em 23/12/2026: o questionário vira um site fixo, criado por você; saiu o ponto “Conferir o questionário antes de enviar”, porque a conferência acontece uma vez, quando o site for criado.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): quem responde vem do cliente; no fictício, a IA responde como a clínica (decisão de 29/12 21h21).

Fase 1 concluída em 23/12/2026.
