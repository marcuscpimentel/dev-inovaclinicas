# Extrair o sistema visual do cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_extrair_sistema`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Lê as peças aprovadas do cliente no Figma e registra fonte, cores, logo, grid e efeitos na ficha. Só lê o que existe; não cria. Uma vez por cliente.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Reunir as peças aprovadas do cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Links do Figma ou arquivos das peças que o cliente já usa e aprovou.

- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "ficha_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "sv_iv", "se_vazio": "esperar", "traz": "identidade visual"}`

### t2 · Extrair o sistema visual

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Fonte, cores, logo, grid e efeitos, a partir das peças. Grava na ficha, não só na pasta da skill.

- **Entrega:**
  - sistema visual (chave: sistema_visual, tipo: texto)
- **Skills:**
  - Sistema do cliente · Skill Lab, a comprar: Extrair do Figma o sistema visual que o cliente já usa.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": [], "conexao": "figma", "grupo": "mcp"}`
  - `{"acoes": ["gravar"], "conexao": "sistema_visual", "grupo": "tabelas"}`
- **Efeitos:**
  - `{"campo": "(uso: base)", "faz": "gravar", "tabela": "sistema_visual", "valor": "sistema_visual"}`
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
