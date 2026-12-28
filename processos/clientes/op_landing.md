# Landing page

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_landing`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T07:40:00.000Z

**Descrição:** Uma página com um objetivo só (campanha ou captação), com texto de conversão e formulário. Mais curta que o site, e o texto pesa mais.

- **Recebe:**
  - marca (chave: marca, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** pronto

## Etapas (8)

### t1 · Definir o objetivo e a oferta da página

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O que a pessoa deve fazer na página e o que ganha com isso.


### t2 · Escrever o texto de conversão

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Mais de uma opção de título e o texto da página, no tamanho de cada bloco.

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

### pA · Escolher o gancho e aprovar o texto

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t2
- **Itens a conferir:**
  - Um título escolhido
  - A oferta está clara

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

### t4 · Direção visual da página

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Como a página vai parecer, dentro do sistema visual digital do cliente.

- **Skills:**
  - Interface · Skill Lab, a comprar: Definir a direção visual de uma página e construir em código.
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "sistema_visual", "grupo": "tabelas"}`
- **Funções:**
  - `{"funcao": "sistema_visual_da_marca", "momento": "antes", "obrigatoria": true, "parametros": [{"nome": "marca", "origem": "do_processo", "valor": "{{recebe.marca}}"}], "quem_produz": "op_sistema_digital", "se_vazio": "esperar", "traz": "sistema visual digital"}`
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Interface (Skill Lab, a comprar)
  > Objetivo: Definir a direção visual de uma página e construir em código.
  > Papel: Designer e desenvolvedor de interface: direção visual antes, código depois. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Conteúdo aprovado, sistema visual digital, referências.
  > Pode: Propor direção visual; escrever HTML e CSS responsivo.
  > Não pode: Mudar o texto aprovado; publicar o site.
  > Roteiro: 1) Ler conteúdo e sistema visual. 2) Propor a direção visual. 3) Construir em HTML. 4) Conferir no celular.
  > Para quando: Para nos pontos de aprovação (wireframe e cliente).
  > Pronto se: Responsivo; Segue o sistema visual.
  > Grava no banco: Código e link de prévia.
  > Contexto: continua
  > Ferramentas: HTML

### t5 · Construir em HTML, com o formulário

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Skills:**
  - Interface · Skill Lab, a comprar: Definir a direção visual de uma página e construir em código.
- **Contexto:** continua
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Interface (Skill Lab, a comprar)
  > Objetivo: Definir a direção visual de uma página e construir em código.
  > Papel: Designer e desenvolvedor de interface: direção visual antes, código depois. Conferir com a skill comprada e ajustar para ler e gravar no banco.
  > Lê do banco: Conteúdo aprovado, sistema visual digital, referências.
  > Pode: Propor direção visual; escrever HTML e CSS responsivo.
  > Não pode: Mudar o texto aprovado; publicar o site.
  > Roteiro: 1) Ler conteúdo e sistema visual. 2) Propor a direção visual. 3) Construir em HTML. 4) Conferir no celular.
  > Para quando: Para nos pontos de aprovação (wireframe e cliente).
  > Pronto se: Responsivo; Segue o sistema visual.
  > Grava no banco: Código e link de prévia.
  > Contexto: continua
  > Ferramentas: HTML
  >
  > Ferramenta na versão anterior: HTML

### t6 · Testes

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Celular, velocidade, links e o formulário chegando.

- **Skills:**
  - Testes de site (guia) · a criar: Checklist de testes antes da aprovação.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Testes de site (guia) (a criar)
  > Objetivo: Checklist de testes antes da aprovação.
  > Papel: Guia para você.
  > Lê do banco: Site ou página.
  > Roteiro: 1) Celular e computador. 2) Velocidade. 3) Links. 4) Formulário de ponta a ponta.
  > Pronto se: Checklist completo.
  > Grava no banco: Resultado dos testes.

### pB · Conferência antes de enviar ao cliente

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t5
- **Itens a conferir:**
  - Testes feitos
  - Formulário testado de ponta a ponta
- **Anotações:**

  > Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): antes se chamava “Aprovação do cliente”. Os itens dele eram conferências internas, por isso o ponto ficou aqui.

## Anotações do processo

Separada de 'Sites e landing pages' em 18/12. Também pode começar à mão, vinda de um Anúncio pago (categoria Marketing). A skill Interface indica código direto, com a direção visual antes.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Preparação do serviço (comum a todos) [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): saíram daqui “Ajustes e publicação”. O envio e a resposta do cliente agora são a “Avaliação do cliente”; os ajustes viram “Alteração de página” e a publicação, “Publicar site ou landing page”.
