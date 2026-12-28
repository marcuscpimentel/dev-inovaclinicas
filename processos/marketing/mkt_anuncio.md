# Anúncio pago

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_anuncio`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Texto e peça de anúncio no tamanho de cada formato, com mais de um gancho para escolher. Diferente do post: é pago, tem limite de caracteres e busca o clique.

- **Resultados possíveis:** pronto

## Etapas (8)

### t1 · Definir objetivo, público e verba

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O que o anúncio quer (clique, mensagem, cadastro), para quem e quanto vai gastar.


### t2 · Escrever os ganchos e os textos de cada formato

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Mais de uma opção de gancho, dentro do limite de caracteres de cada formato.

- **Skills:**
  - Copy Lab · Skill Lab, a comprar: Escrever o texto da peça com mais de uma opção de gancho.
  - Formatos · Skill Lab, a comprar: Ajustar o texto ao formato e aos limites de cada canal.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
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

### pA · Escolher o gancho

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Um gancho escolhido

### t3 · Humanizar o texto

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

### t4 · Montar a peça em cada tamanho

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Feed, story e os outros tamanhos que o anúncio usar.

- **Skills:**
  - Montagem no Figma · Skill Lab, a comprar: Montar a peça no Figma com texto, imagens e sistema visual.
  - Diagramação técnica · Skill Lab, a comprar: Acertar alinhamentos, margens, legibilidade e exportação.
- **Conexões:**
  - `{"acoes": [], "conexao": "figma", "grupo": "mcp"}`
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
  >
  > Ferramenta na versão anterior: Figma (MCP)

### t5 · Revisão de arte

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Cada problema vem como grave ou sugestão.

- **Skills:**
  - Revisão de arte · Skill Lab, a comprar: Revisar a peça contra o briefing e a ficha, apontando grave ou sugestão.
- **Contexto:** novo
- **Anotações:**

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

### pB · Aprovar o anúncio

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t4
- **Itens a conferir:**
  - Texto dentro do limite de cada formato
  - Sem promessa de resultado médico

### t6 · Publicar o anúncio e acompanhar

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Você publica e paga na plataforma de anúncios; o sistema não gasta nada sozinho.

- **Conexões:**
  - `{"acoes": [], "conexao": "gerenciador_de_anuncios", "grupo": "api"}`
- **Anotações:**

  > Ferramenta na versão anterior: Gerenciador de anúncios

## Anotações do processo

Processo sugerido a partir das skills Formatos e Copy Lab. Depois: pode levar a uma Landing page, aplicada à mão.
