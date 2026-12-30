# Identidade visual: desenvolvimento e manual

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_iv_desenvolvimento`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Logo base, variações, templates, mini manual e entrega, a partir da direção já escolhida. Cria a marca.

- **Resultados possíveis:** pronto
- **Memória:** manda mudanças para a parte “memória da marca”
- **Blocos:** Identidade visual, Serviços do cliente (antigo)

## Etapas (7)

### t1 · Criar o ícone/logo base em SVG

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Skills:**
  - Logo em SVG · a criar: Desenhar o ícone e o logo base em SVG a partir da direção escolhida.
- **Anotações:**

  > Veio de Identidade visual (t4).
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Logo em SVG (a criar)
  > Objetivo: Desenhar o ícone e o logo base em SVG a partir da direção escolhida.
  > Papel: Desenhista do logo base.
  > Lê do banco: Direção escolhida, referências, nome da marca.
  > Pode: Gerar SVG limpo, com versão colorida e monocromática.
  > Não pode: Decidir a direção; usar fonte sem licença.
  > Roteiro: 1) Ler a direção. 2) Desenhar opções em SVG. 3) Gerar colorido e monocromático.
  > Para quando: Para no ponto 'Logo aprovado'.
  > Pronto se: SVG válido; Duas versões.
  > Grava no banco: Arquivos SVG.
  > Contexto: novo
  > Ferramentas: SVG

### t2 · Criar as variações

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Outras cores, versões secundárias.

- **Anotações:**

  > Veio de Identidade visual (t5).

### pA · Logo aprovado

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1, t2
- **Itens a conferir:**
  - Segue a direção escolhida
  - Versões colorida e monocromática

### t3 · Organizar tudo em templates

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Anotações:**

  > Em aberto: quais templates comprar primeiro? Veio de Identidade visual (t6).

### t4 · Mini manual de marca

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Paleta, tipografia, usos corretos e incorretos.

- **Skills:**
  - Mini manual de marca (guia) · a criar: Roteiro e checklist do mini manual de marca.
- **Anotações:**

  > Veio de Identidade visual (t7).
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Mini manual de marca (guia) (a criar)
  > Objetivo: Roteiro e checklist do mini manual de marca.
  > Papel: Guia para você.
  > Lê do banco: Logo e variações aprovados.
  > Roteiro: 1) Paleta com códigos. 2) Tipografia. 3) Usos corretos e incorretos. 4) Áreas de proteção.
  > Pronto se: Todos os itens.
  > Grava no banco: Manual.

### t5 · Revisão de arte

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Confere logo, templates e manual; cada problema vem como grave ou sugestão.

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

### t6 · Entrega dos arquivos

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Entrega os arquivos da identidade (logo, variações, templates e mini manual). A identidade aprovada vai para a memória da marca pelo Atualizar a memória da marca, no fim do bloco Identidade visual.

- **Entrega:**
  - identidade visual (chave: identidade_visual, tipo: arquivo)
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "marca", "grupo": "tabelas"}`
- **criterios:** `["Arquivos finais na pasta de entregas"]`
- **Anotações:**

  > Veio de Identidade visual (t8).

## Anotações do processo

Parte 2 da Identidade visual, separada em 18/12. Depois: Extrair o sistema visual e Papelaria.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Identidade visual: pesquisa e direções [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): saíram daqui “Aprovação final” [itens: Cliente aprovou o manual e os arquivos, Arquivos finais na pasta de entregas]. A aprovação do cliente agora é a “Avaliação do cliente”; mudança pedida vira “Alteração da identidade visual”. O item “Arquivos finais na pasta de entregas” foi para a etapa “Entrega dos arquivos”.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): entrega a identidade como arquivo (teste 4); não grava mais a ficha direto.

Fase 1 concluída em 29/12/2026.
