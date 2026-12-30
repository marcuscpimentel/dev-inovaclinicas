# Sistema visual para o digital

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_sistema_digital`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Completa a identidade para telas e redes: mais cores, tipos e componentes. Diferente da Extração, que só lê, e da Identidade visual, que cria a marca.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto
- **Memória:** manda mudanças para a parte “memória da marca”; lê a parte “memória da marca”
- **Blocos:** Identidade visual

## Etapas (5)

### t1 · Levantar o que falta para o digital

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Compara o sistema visual com o que um site e as redes pedem: duas ou três cores não bastam para um site.

- **Recebe:**
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
- **Skills:**
  - Lacunas do sistema visual · a criar: Comparar o sistema visual com o que site e redes pedem.
- **Contexto:** novo
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "sistema_visual", "grupo": "tabelas"}`
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Lacunas do sistema visual (a criar)
  > Objetivo: Comparar o sistema visual com o que site e redes pedem.
  > Papel: Analista do sistema visual para telas.
  > Lê do banco: Sistema visual da ficha.
  > Pode: Listar o que falta (cores, tipos, componentes).
  > Não pode: Criar a solução final.
  > Roteiro: 1) Ler o sistema visual. 2) Comparar com a lista do digital. 3) Listar lacunas com prioridade.
  > Para quando: Sem sistema visual: para (o sistema indica Extrair).
  > Pronto se: Lista de lacunas.
  > Grava no banco: Lista de lacunas.
  > Contexto: novo

### t2 · Criar as cores, os tipos e os componentes que faltam

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Paleta ampliada, escala de tipos, botões, cards e ícones.

- **Conexões:**
  - `{"acoes": [], "conexao": "figma", "grupo": "mcp"}`
- **Anotações:**

  > Ferramenta na versão anterior: Figma

### t3 · Revisão de arte

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Confere a coerência com a identidade; cada problema vem como grave ou sugestão.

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

### pA · Sistema digital aprovado

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Coerente com a identidade do cliente
  - Serve para site e para redes

### t4 · Mandar para a memória

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Manda o sistema visual digital aprovado para o Atualizar a memória da marca, sem gravar direto.

- **Entrega:**
  - sistema visual digital (chave: sistema_visual_digital, tipo: texto)
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "sistema_visual", "grupo": "tabelas"}`

## Anotações do processo

Começa quando um site, landing page ou post precisa e a ficha não tem o sistema visual digital: o sistema indica este processo. Veio do artefato (Sites t3 e Social media t4).

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): “Registrar na ficha” virou “Mandar para a memória” (teste 7; decisão de 29/12 21h14).

Fase 1 concluída em 29/12/2026.
