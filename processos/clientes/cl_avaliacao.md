# Avaliação do cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `cl_avaliacao`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio)
- **Criado em:** 2026-12-23T07:40:00.000Z · **Atualizado em:** 2026-12-23T23:20:00.000Z

**Descrição:** Envia um trabalho ao cliente, registra a resposta e o feedback, e propõe o que o retorno muda na memória da marca.

- **Recebe:**
  - peça (chave: peca, obrigatoria: sim, tipo: arquivo)
  - cliente (assunto: sim, chave: cliente, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** aprovado, alteracao_pontual, alteracao_maior
- **entrega_de:** pA
- **resultado_de:** {"etapa": "pA", "item": "resposta"}
- **avalia:** ["aprovado"]

## Etapas (3)

### t1 · Enviar ao cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Manda a peça para aprovação. Posts do mês vão em lote, junto com os outros posts, não post a post.

- **Recebe:**
  - peça (chave: peca, de: recebe, valor: peca)
- **Entrega:**
  - enviado em (chave: enviado_em, tipo: data)
- **Anotações:**

  > Junta o que estava em “Enviar ao cliente em lote” (Post estático, Post carrossel e Story) e “Enviar ao cliente” (Peça gráfica avulsa).

### pA · Registrar a resposta e o feedback do cliente

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Registre a resposta do cliente em uma de três:
  > - Aprovado.
  > - Alteração pontual: pequena e objetiva, que não precisa voltar para o cliente ver (ex.: trocar uma palavra, um preço, uma foto por outra que ele indicou). Depois de feita, o trabalho já é finalizado.
  > - Alteração maior: muda algo que o cliente precisa conferir de novo. Depois de feita, volta para esta avaliação.
  > Na dúvida, pergunte ao cliente que tipo de alteração é.

- **Itens a conferir:**
  - Resposta registrada: aprovado, alteração pontual ou alteração maior
  - Feedback do cliente anotado com as palavras dele
- **Entrega:**
  - resposta (chave: resposta, tipo: opcao)
  - feedback do cliente (chave: comentario, tipo: texto_longo)
- **Anotações:**

  > Junta os pontos “Aprovação do cliente” do Post estático, Post carrossel, Story, Peça gráfica avulsa, Landing page e Site institucional, a “Aprovação final” da Identidade visual e o “Roteiro aprovado” da Preparação para vídeo.

### t2 · Propor mudanças na memória da marca

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo: cada avaliação deixa o conhecimento do cliente um pouco melhor. É melhoria contínua: soma ao que já existe, não refaz e não estraga o que está funcionando.
  >
  > Antes, leia o que já sabemos: a memória da marca. Depois compare com o retorno desta avaliação: a resposta, o feedback com as palavras do cliente e a peça avaliada.
  >
  > Proponha só o que muda alguma coisa, em três tipos:
  > 1. Novo: algo que ainda não sabíamos. Ex.: "prefere fotos reais da equipe a imagens de banco".
  > 2. Ajuste: um trecho da memória que o retorno mostrou estar incompleto ou errado. Diga qual é, o texto novo e o trecho do retorno que justifica.
  > 3. Confirmação: o retorno reforça algo que já está lá. Não vira item novo; só registre que foi confirmado, para sabermos o que é sólido.
  >
  > Regras:
  > - Aprovação sem comentário também ensina: o que deu certo e por quê.
  > - Só o que vale para os próximos trabalhos deste cliente. Preferência de uma peça só não vira regra.
  > - Nunca proponha mudar ou desligar o que o retorno não contradisse.
  > - Cada item diz onde vale: a marca toda, um serviço ou um tipo de peça.
  >
  > As mudanças não são gravadas aqui: vão para o processo “Atualizar a memória da marca”, onde você aprova antes de gravar.
  > Quando o que foi avaliado é o próprio Entendimento da marca, o retorno sobre a marca já entra pelo entendimento. Aqui, proponha só o que é sobre o jeito de trabalhar com o cliente (como ele aprova, prazos, comunicação).

- **Recebe:**
  - feedback do cliente (chave: feedback, de: etapa, valor: pA.comentario)
  - resposta (chave: resposta, de: etapa, valor: pA.resposta)
  - peça avaliada (chave: peca, de: recebe, valor: peca)
- **Entrega:**
  - mudanças propostas para a memória (chave: mudancas_propostas, tipo: texto_longo)
  - o que foi confirmado (chave: confirmados, tipo: lista)
- **Skills:**
  - Propostas de melhoria da memória da marca (descricao: PAPEL
Quem faz cada avaliação do cliente deixar o conhecimento sobre ele um pouco melhor. É melhoria contínua: soma ao que existe, corrige o que estava errado e nunca estraga o que está funcionando.

O QUE A SKILL PRECISA SABER
- Ler feedback de cliente: separar o que é sobre esta peça (gosto pontual) do que revela um padrão (preferência que vale para os próximos trabalhos).
- Ler também a aprovação sem comentário: o que deu certo e por quê, comparando com o que costuma ser pedido.
- Comparar o retorno com o que já sabemos (a memória da marca) e classificar: novo, ajuste de algo existente, confirmação.
- Escrever um aprendizado bom: uma frase, acionável, com onde vale (marca toda, um serviço, um tipo de peça). Ex.: "Em posts de serviço, prefere foto real da equipe a imagem de banco".
- Reconhecer sinais fracos: um comentário isolado vira hipótese a acompanhar, não regra.

COMO RACIOCINA (ROTEIRO)
1. Ler a memória da marca.
2. Ler a peça avaliada, a resposta e o feedback nas palavras do cliente.
3. Listar o que o retorno ensina e classificar cada item.
4. Para ajustes, citar o aprendizado ou campo atual, o texto novo e o trecho do retorno que justifica.
5. Registrar as confirmações separadas, sem virar item novo.

LÊ
A memória da marca, a peça avaliada, a resposta e o feedback.

ENTREGA E GRAVA
Mudanças propostas para a memória (novas e ajustes) e o que foi confirmado. Quem grava é o processo “Atualizar a memória da marca”, depois da sua aprovação.

PRONTO SE
- Cada item tem base no retorno.
- Cada item diz onde vale.
- Nada que o retorno não contradisse foi proposto para mudar.

NÃO PODE
- Transformar gosto de uma peça em regra.
- Propor mudar trecho da memória sem retorno que o contradiga.
- Gravar sem a sua aprovação.

PARA QUANDO
Não grava nada: entrega as propostas para o “Atualizar a memória da marca”, onde você aprova.

ARQUIVOS DE APOIO A CRIAR
- Exemplos de feedback real classificado (pontual, padrão, sinal fraco).
- Exemplos de aprendizados bem e mal escritos.

COMO MELHORA
O que você recusa ou edita no ponto “Aprovar as mudanças na memória” ensina a skill a propor melhor.)
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "ficha_da_marca", "momento": "antes", "obrigatoria": false, "parametros": [{"nome": "cliente", "origem": "do_processo", "valor": "{{recebe.cliente}}"}], "se_vazio": "seguir", "traz": "a memória atual da marca"}`

## Anotações do processo

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): processo criado para seguir a regra. Rascunho mínimo, para você completar.

Mudado em 23/12/2026: acrescentados o feedback do cliente e os aprendizados, que você aprova. Eles ficam ligados à marca, para os próximos trabalhos dela.

23/12/2026: saiu o ponto “Aprovar os aprendizados”. As propostas vão para “Atualizar a memória da marca”, que tem o seu ponto de aprovação (gatilho au_20).
