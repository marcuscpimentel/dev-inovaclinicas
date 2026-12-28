# Questionário da marca (sem identidade visual)

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_quest_sem`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** etapa 1 (entrevista) em 23/12/2026
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-23T23:00:00.000Z

**Descrição:** Para quem ainda não tem identidade: as perguntas da marca e, se quiser, exemplos de coisas de que gosta.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - marca (chave: marca, obrigatoria: sim, tipo: referencia)
- **Resultados possíveis:** pronto
- **entrega_de:** t3

## Etapas (3)

### t1 · Separar o link do questionário

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O questionário é um site da agência, feito por você (pendência no Buffer: “Criar os sites dos questionários da marca”). Aqui você só separa o link certo para este cliente.

- **Entrega:**
  - link do questionário (chave: link_do_questionario, tipo: link)
- **Anotações:**

  > Mudado em 23/12/2026: antes o agente montava um questionário para cada cliente. O conteúdo das perguntas foi para a pendência no Buffer.

### t2 · Enviar ao cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Manda o link com uma mensagem curta: por que isso importa para o trabalho dele e quanto tempo leva.

- **Recebe:**
  - link do questionário (chave: link_do_questionario, de: etapa, valor: t1.link_do_questionario)
- **Entrega:**
  - enviado em (chave: enviado_em, tipo: data)

### t3 · Receber as respostas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Acompanha até o cliente responder. Sem resposta em 3 dias, manda um lembrete gentil.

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
