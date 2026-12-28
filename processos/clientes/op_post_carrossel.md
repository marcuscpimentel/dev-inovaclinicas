# Post carrossel

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_post_carrossel`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T07:40:00.000Z

**Descrição:** Carrossel pela trilha completa de arte, com o roteiro slide a slide. O roteiro é o que o separa do post estático.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto
- **entrega_de:** t12

## Etapas (14)

### t1 · Briefing da peça

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo, público, mensagem e formato do carrossel, a partir do item da agenda e da ficha da marca.

- **Skills:**
  - Arte (/arte) · Skill Lab, a comprar: Transformar o item da agenda num briefing de peça claro.
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "ficha_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "op_onboarding", "se_vazio": "esperar", "traz": "tom de voz"}`
- **Anotações:**

  > No harness, cada fase da trilha de arte é uma tarefa; o avanço automático do /arte não é usado, para a decisão ficar nos pontos.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Arte (/arte) (Skill Lab, a comprar)
  > Objetivo: Transformar o item da agenda num briefing de peça claro.
  > Papel: Planejador da peça: define objetivo, público, mensagem e formato antes de qualquer criação. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Item da agenda (tema, tipo, pilar, data), ficha da marca (posicionamento, público, tom de voz), publicações recentes.
  > Pode: Escrever o briefing; sugerir formato e ângulo.
  > Não pode: Escrever o texto final; escolher cores; avançar sozinho para a próxima fase do /arte.
  > Roteiro: 1) Ler o item e a ficha. 2) Definir objetivo e público. 3) Definir a mensagem principal e o formato. 4) Gravar o briefing.
  > Para quando: Se faltar tema ou ficha da marca: para e avisa.
  > Pronto se: Objetivo, público, mensagem e formato preenchidos.
  > Grava no banco: Briefing da peça.
  > Contexto: novo

### t2 · Roteiro slide a slide

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > A história do carrossel, do gancho do primeiro slide à chamada do último.

- **Skills:**
  - Narrativa de conteúdo · Skill Lab, a comprar: Escrever o roteiro do carrossel slide a slide.
- **Contexto:** continua
- **Anotações:**

  > É o que separa o carrossel do post estático.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Narrativa de conteúdo (Skill Lab, a comprar)
  > Objetivo: Escrever o roteiro do carrossel slide a slide.
  > Papel: Roteirista do carrossel: história com começo, meio e fim. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Briefing da peça, ficha da marca.
  > Pode: Definir o gancho do 1º slide, a sequência e a chamada final.
  > Não pode: Escrever a legenda; decidir a arte.
  > Roteiro: 1) Ler o briefing. 2) Definir o gancho. 3) Distribuir a ideia pelos slides. 4) Fechar com a chamada.
  > Para quando: Para no ponto 'Aprovar a ficha da peça'.
  > Pronto se: Um texto curto por slide; Começo, meio e fim.
  > Grava no banco: Roteiro do carrossel.
  > Contexto: continua

### t3 · Direção de arte

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Ficha da peça: composição, hierarquia, cores e imagens, dentro do sistema visual da marca.

- **Skills:**
  - Direção de arte · Skill Lab, a comprar: Escrever a ficha da peça: composição, hierarquia, cores e imagens.
- **Contexto:** continua
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "sistema_visual", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "sistema_visual_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "op_sistema_digital", "se_vazio": "esperar", "traz": "sistema visual digital"}`
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Direção de arte (Skill Lab, a comprar)
  > Objetivo: Escrever a ficha da peça: composição, hierarquia, cores e imagens.
  > Papel: Diretor de arte: decide como a peça vai parecer, dentro do sistema visual. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Briefing da peça, roteiro (se carrossel), sistema visual digital da marca.
  > Pode: Propor composição, hierarquia, uso de cor e tipo de imagem.
  > Não pode: Escrever o texto final; sair do sistema visual da marca.
  > Roteiro: 1) Ler briefing e sistema visual. 2) Definir composição e hierarquia. 3) Definir imagens e cores. 4) Gravar a ficha da peça.
  > Para quando: Sempre para no ponto 'Aprovar a ficha da peça'.
  > Pronto se: Ficha completa e coerente com a marca.
  > Grava no banco: Ficha da peça.
  > Contexto: continua

### pA · Aprovar a ficha da peça

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2, t3
- **Itens a conferir:**
  - Roteiro com começo, meio e fim
  - Direção de arte coerente com a marca
- **Anotações:**

  > A skill Direção de arte já pede a sua aprovação: é este ponto.

### t4 · Texto: ganchos, slides e legenda

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Mais de uma opção de gancho, o texto de cada slide e a legenda.

- **Skills:**
  - Copy Lab · Skill Lab, a comprar: Escrever o texto da peça com mais de uma opção de gancho.
  - Formatos · Skill Lab, a comprar: Ajustar o texto ao formato e aos limites de cada canal.
- **Contexto:** novo
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Copy Lab (Skill Lab, a comprar)
  > Objetivo: Escrever o texto da peça com mais de uma opção de gancho.
  > Papel: Redator: escreve ganchos, textos e legenda no tom da marca. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Briefing, roteiro (se houver), tom de voz, proibições da marca.
  > Pode: Escrever várias opções de gancho e o texto completo.
  > Não pode: Prometer resultado médico; escolher o gancho sozinho.
  > Roteiro: 1) Ler briefing e tom. 2) Escrever 3 ou mais ganchos. 3) Escrever o texto e a legenda. 4) Gravar as opções.
  > Para quando: Para no ponto 'Escolher o gancho': escolher é decisão do Marcus.
  > Pronto se: Mais de uma opção de gancho; Sem promessa de resultado médico.
  > Grava no banco: Ganchos, texto e legenda.
  > Contexto: novo
  >
  > SKILL Formatos (Skill Lab, a comprar)
  > Objetivo: Ajustar o texto ao formato e aos limites de cada canal.
  > Papel: Especialista em formato: tamanho, limite de caracteres e corte por canal. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Texto, formato pedido (feed, story, anúncio, página).
  > Pode: Encurtar e adaptar ao limite.
  > Não pode: Mudar a mensagem.
  > Roteiro: 1) Ver o formato. 2) Conferir limites. 3) Adaptar.
  > Para quando: Texto que não cabe sem perder a mensagem: para e avisa.
  > Pronto se: Dentro do limite de cada formato.
  > Grava no banco: Texto por formato.
  > Contexto: continua

### pB · Escolher o gancho

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t4
- **Itens a conferir:**
  - Um gancho escolhido
- **Anotações:**

  > O Copy Lab entrega mais de um gancho: escolher é decisão sua.

### t5 · Humanizar o texto

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Tira a cara de IA do texto escolhido.

- **Skills:**
  - Humanização · Skill Lab, a comprar: Tirar a cara de IA do texto escolhido.
- **Contexto:** continua
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Humanização (Skill Lab, a comprar)
  > Objetivo: Tirar a cara de IA do texto escolhido.
  > Papel: Editor de texto: deixa o texto natural, sem mudar a mensagem. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Texto escolhido e tom de voz.
  > Pode: Reescrever frases, cortar clichês de IA.
  > Não pode: Mudar a mensagem ou o gancho escolhido.
  > Roteiro: 1) Ler o texto. 2) Trocar frases genéricas e clichês. 3) Conferir o tom.
  > Para quando: Se mudar o sentido: para e avisa.
  > Pronto se: Mesma mensagem, sem cara de IA.
  > Grava no banco: Texto final.
  > Contexto: continua

### t6 · Escrever o prompt das imagens

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Só se a peça pedir foto gerada; senão, dispensar.

- **Skills:**
  - Prompt de imagem · Skill Lab, a comprar: Escrever o prompt de uma foto gerada para a peça.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Prompt de imagem (Skill Lab, a comprar)
  > Objetivo: Escrever o prompt de uma foto gerada para a peça.
  > Papel: Diretor de foto: descreve a imagem para o gerador. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Ficha da peça e sistema visual.
  > Pode: Escrever o prompt e variações.
  > Não pode: Gerar a imagem (continua manual, Q-029); pedir imagem de pessoa real identificável.
  > Roteiro: 1) Ler a ficha. 2) Descrever cena, luz, enquadramento e estilo. 3) Gravar o prompt.
  > Para quando: Peça que não pede foto gerada: dispensar a etapa.
  > Pronto se: Prompt pronto para colar no gerador.
  > Grava no banco: Prompt da imagem.
  > Contexto: novo
  > Ferramentas: Nano Banana (manual)

### t7 · Gerar ou escolher as imagens

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Foto gerada pelo prompt, imagem de banco público ou material do cliente.

- **Conexões:**
  - `{"acoes": [], "conexao": "nano_banana", "grupo": "api"}`
- **Anotações:**

  > Gerar a imagem continua manual por enquanto (Q-029).
  >
  > Ferramenta na versão anterior: Nano Banana

### t8 · Montar no Figma

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Monta a peça com o texto e as imagens, no sistema visual da marca.

- **Skills:**
  - Montagem no Figma · Skill Lab, a comprar: Montar a peça no Figma com texto, imagens e sistema visual.
- **Conexões:**
  - `{"acoes": [], "conexao": "figma", "grupo": "mcp"}`
  - `{"acoes": ["ler"], "conexao": "sistema_visual", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "sistema_visual_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "op_sistema_digital", "se_vazio": "esperar", "traz": "sistema visual digital"}`
- **Anotações:**

  > Precisa do Figma Professional ou superior: no plano grátis o MCP do Figma só lê.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Montagem no Figma (Skill Lab, a comprar)
  > Objetivo: Montar a peça no Figma com texto, imagens e sistema visual.
  > Papel: Montador: aplica a ficha da peça no Figma. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Ficha da peça, texto final, imagens, sistema visual digital, arquivo-modelo do Figma.
  > Pode: Criar e editar frames pelo MCP do Figma.
  > Não pode: Mudar a direção de arte aprovada. Precisa do Figma Professional: no grátis o MCP só lê.
  > Roteiro: 1) Abrir o modelo. 2) Montar seguindo a ficha. 3) Aplicar texto e imagens. 4) Gravar o link do frame.
  > Para quando: Sem acesso de escrita no Figma: para e avisa.
  > Pronto se: Peça montada e link do frame gravado.
  > Grava no banco: Link do frame no Figma.
  > Contexto: continua
  > Ferramentas: Figma (MCP)
  >
  > Ferramenta na versão anterior: Figma (MCP)

### t9 · Diagramação técnica

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Alinhamentos, margens, legibilidade no celular e exportação no tamanho certo.

- **Skills:**
  - Diagramação técnica · Skill Lab, a comprar: Acertar alinhamentos, margens, legibilidade e exportação.
- **Contexto:** continua
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Diagramação técnica (Skill Lab, a comprar)
  > Objetivo: Acertar alinhamentos, margens, legibilidade e exportação.
  > Papel: Finalizador técnico: deixa a peça pronta para tela ou impressão. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Peça montada, formato de saída (tela ou impressão).
  > Pode: Ajustar grid, margens, tamanhos e exportar.
  > Não pode: Mudar decisão criativa.
  > Roteiro: 1) Conferir grid e margens. 2) Conferir legibilidade no celular (ou sangria, se impresso). 3) Exportar no tamanho certo.
  > Para quando: Problema que exige mudar a arte: para e avisa.
  > Pronto se: Legível no celular; Arquivo no tamanho certo.
  > Grava no banco: Arquivos exportados.
  > Contexto: continua
  > Ferramentas: Figma (MCP)

### t10 · Revisão de arte

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Confere a peça com o briefing e a ficha; cada problema vem como grave (bloqueia) ou sugestão.

- **Skills:**
  - Revisão de arte · Skill Lab, a comprar: Revisar a peça contra o briefing e a ficha, apontando grave ou sugestão.
- **Contexto:** novo
- **Anotações:**

  > Revisão sempre com contexto novo (nota de skills).
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Revisão de arte (Skill Lab, a comprar)
  > Objetivo: Revisar a peça contra o briefing e a ficha, apontando grave ou sugestão.
  > Papel: Revisor: confere sem herdar a intenção de quem fez. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Briefing e peça pronta, e só isso.
  > Pode: Apontar problemas com evidência.
  > Não pode: Corrigir decisão criativa sozinho.
  > Roteiro: 1) Ler o briefing. 2) Olhar a peça. 3) Listar problemas: grave (bloqueia) ou sugestão, com onde e por quê.
  > Para quando: Para no ponto de revisão.
  > Pronto se: Cada problema classificado e com evidência.
  > Grava no banco: Relatório de revisão.
  > Contexto: novo

### pC · Revisão interna

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t8, t9
- **Itens a conferir:**
  - Nenhum problema grave da revisão em aberto
  - Texto legível no celular

### t12 · Ajustes finais e exportação

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O entregável fica pronto; sem data, ele espera na reserva.

- **Entrega:**
  - arquivos do post (chave: arquivos_do_post, tipo: arquivo)

## Anotações do processo

A Agenda mensal aplica um destes para cada entregável do mês nesse formato, depois do ponto 'Aprovar a agenda'. Também pode rodar à mão ou por rotina, como nos posts da agência. Depois: Publicar e registrar, quando o entregável ganha data.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Agenda mensal de conteúdos (depois de pA) [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): saíram daqui “Enviar ao cliente em lote” (Junto com os outros posts do mês, não post a post.); “Aprovação do cliente” [itens: Aprovado pelo cliente, Enviado em lote, não post a post]. O envio e a resposta do cliente agora são o processo “Avaliação do cliente”; mudança pedida vira “Alteração de arte”. O processo termina no post pronto.
