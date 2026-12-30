# Questionário da marca (com identidade visual)

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_quest_com`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Para quem já tem identidade: as perguntas da marca e o que o cliente gosta, não gosta e mudaria na identidade atual.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - marca (chave: marca, obrigatoria: sim, tipo: referencia)
- **Resultados possíveis:** pronto
- **entrega_de:** t3
- **Blocos:** Entrada com identidade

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

  > Acompanha até o cliente responder. Sem resposta em 3 dias, manda um lembrete gentil. Guarda os arquivos da identidade na pasta do cliente.

- **Entrega:**
  - respostas (chave: respostas, tipo: json)
  - arquivos da identidade (chave: arquivos_da_identidade, tipo: arquivo)
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "resposta_formulario", "grupo": "tabelas"}`
  - `{"acoes": ["enviar"], "conexao": "drive", "grupo": "arquivos"}`
- **Funções:**
  - `{"funcao": "respostas_do_contato", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "cliente", "origem": "do_processo", "valor": "{{recebe.cliente}}"}], "se_vazio": "esperar"}`
- **Efeitos:**
  - `{"campo": "identidade_visual_link", "faz": "gravar", "tabela": "marca", "valor": "arquivos_da_identidade"}`
- **depois_de_dias:** `1`

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.

Mudado em 23/12/2026: o questionário vira um site fixo, criado por você; saiu o ponto “Conferir o questionário antes de enviar”, porque a conferência acontece uma vez, quando o site for criado.

Fase 1 concluída em 23/12/2026.
