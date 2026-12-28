# Papelaria

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_papelaria`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Aplica a identidade aprovada nos templates de papelaria.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto

## Etapas (6)

### t1 · Partir da identidade visual já aprovada

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "ficha_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "sv_iv", "se_vazio": "esperar", "traz": "identidade visual"}`

### t2 · Aplicar nos templates

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Cartão, receituário, papel timbrado, envelopes, etc.

- **Skills:**
  - Diagramação técnica · Skill Lab, a comprar: Acertar alinhamentos, margens, legibilidade e exportação.
- **Anotações:**

  > Em aberto: quais templates comprar primeiro?
  >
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

### t3 · Revisar medidas e preparar arquivos para impressão

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Skills:**
  - Diagramação técnica · Skill Lab, a comprar: Acertar alinhamentos, margens, legibilidade e exportação.
- **Anotações:**

  > Ideia acrescentada pelo Claude no rascunho.
  >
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

### t5 · Revisão de arte

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Confere as peças com a identidade; cada problema vem como grave ou sugestão.

- **Skills:**
  - Revisão de arte · Skill Lab, a comprar: Revisar a peça contra o briefing e a ficha, apontando grave ou sugestão.
- **Contexto:** novo
- **Anotações:**

  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): etapa nova (Skill Lab).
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

### pA · Aprovação

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2, t3
- **Itens a conferir:**
  - Segue a identidade aprovada
  - Medidas e arquivos prontos para impressão
- **Anotações:**

  > No rascunho original: "Aprovação e entrega".
  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): itens de conferência acrescentados.

### t4 · Entrega

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): agora começa depois de 'Identidade visual: desenvolvimento e manual' (antes, da Identidade visual inteira). Cliente que já tem identidade: aplicar à mão. Revisão de arte antes da aprovação.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Identidade visual: desenvolvimento e manual [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.
