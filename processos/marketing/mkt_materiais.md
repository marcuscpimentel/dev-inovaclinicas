# Materiais para o comercial

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mkt_materiais`
- **Setor:** Marketing
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Peças de apoio à venda da agência: apresentação, portfólio e modelos de proposta.

- **Resultados possíveis:** pronto

## Etapas (7)

### t1 · Definir o material e para quem é

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Que peça, para que momento da venda e para que tipo de clínica.


### t2 · Escrever o conteúdo

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Texto da peça, em seções.

- **Skills:**
  - Copy Lab · Skill Lab, a comprar: Escrever o texto da peça com mais de uma opção de gancho.
  - Humanização · Skill Lab, a comprar: Tirar a cara de IA do texto escolhido.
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

### pA · Aprovar o conteúdo

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Fala do que a agência faz de verdade
  - Tom da marca da agência

### t3 · Diagramar

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Skills:**
  - Diagramação técnica · Skill Lab, a comprar: Acertar alinhamentos, margens, legibilidade e exportação.
- **Conexões:**
  - `{"acoes": [], "conexao": "figma", "grupo": "mcp"}`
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
  >
  > Ferramenta na versão anterior: Figma (MCP)

### t4 · Revisão de arte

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

### pB · Aprovar o material

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - Pronto para mandar a um cliente

### t5 · Guardar na pasta do comercial

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Entrega:**
  - material do comercial (chave: material_do_comercial, tipo: texto)

## Anotações do processo

Depois: usados no Acompanhamento de lead e em Montar proposta. Specs: D-017, ATA de 07/12 §9.
