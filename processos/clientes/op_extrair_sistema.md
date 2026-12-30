# Extrair o sistema visual do cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_extrair_sistema`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Lê os arquivos da identidade que o cliente mandou no Questionário da marca (com identidade visual) e manda fonte, cores, logo, grid e efeitos para a memória da marca. Só lê o que existe; não cria.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
  - arquivos da identidade (chave: arquivos_da_identidade, obrigatoria: não, tipo: arquivo)
- **Resultados possíveis:** pronto
- **Memória:** manda mudanças para a parte “memória da marca”
- **Blocos:** Entrada com identidade, Serviços do cliente (antigo)

## Etapas (3)

### t1 · Reunir os arquivos da identidade

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Parte dos arquivos que vieram no Questionário da marca (com identidade visual). Peça mais ao cliente só se faltar. Os Figmas são da agência, não do cliente.

- **Recebe:**
  - arquivos da identidade (chave: arquivos_da_identidade, de: recebe, valor: arquivos_da_identidade)
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`

### t2 · Extrair o sistema visual

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Fonte, cores, logo, grid e efeitos, a partir dos arquivos. Não grava na ficha: entrega para o Atualizar a memória da marca.

- **Entrega:**
  - sistema visual (chave: sistema_visual, tipo: texto)
- **Skills:**
  - Sistema do cliente · Skill Lab, a comprar: Extrair do Figma o sistema visual que o cliente já usa.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": [], "conexao": "figma", "grupo": "mcp"}`
  - `{"acoes": ["gravar"], "conexao": "sistema_visual", "grupo": "tabelas"}`
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Sistema do cliente (Skill Lab, a comprar)
  > Objetivo: Extrair do Figma o sistema visual que o cliente já usa.
  > Papel: Leitor do sistema visual existente: só registra o que já existe. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Links do Figma das peças aprovadas do cliente.
  > Pode: Ler arquivos do Figma pelo MCP; registrar fontes, cores, logo, grid e efeitos.
  > Não pode: Criar ou 'melhorar' cores e fontes; preencher lacuna inventando.
  > Roteiro: 1) Abrir as peças. 2) Listar fontes, cores (com código), logo, grid e efeitos. 3) Marcar o que se repete em todas. 4) Gravar na ficha.
  > Para quando: Peças contraditórias (duas paletas diferentes): para e pergunta.
  > Pronto se: Cada item com a peça de onde saiu; Nada inventado.
  > Grava no banco: Sistema visual na ficha da marca (não só na pasta da skill).
  > Contexto: novo
  > Ferramentas: Figma (MCP)
  >
  > Ferramenta na versão anterior: Figma (MCP)

### pA · Sistema visual conferido

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Cores e fontes batem com as peças
  - Nada inventado: só o que existe nas peças

## Anotações do processo

Cliente que já tem identidade: aplicar à mão depois da Preparação do serviço. Quem precisa do sistema visual aponta para este processo quando ele falta.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Identidade visual: desenvolvimento e manual [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): parte dos arquivos do questionário com identidade; manda para a memória pelo Atualizar a memória da marca (decisão de 29/12 21h14 e 21h41).

Fase 1 concluída em 29/12/2026.
