# Preparação para vídeo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_video`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-23T07:40:00.000Z

**Descrição:** Reunir o material da clínica, criar material extra, questionário e roteiro. Comum aos dois tipos de edição (A: pessoas falando; B: organizacional).

- **Resultados possíveis:** pronto
- **entrega_de:** t4

## Etapas (4)

### t1 · Reunir o material que a clínica já tem

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)

### t2 · Criar material extra, se precisar

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > IA generativa ou não.

- **Skills:**
  - Prompt de imagem · Skill Lab, a comprar: Escrever o prompt de uma foto gerada para a peça.
- **Anotações:**

  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): a skill Prompt de imagem escreve o prompt quando o material extra for imagem gerada.
  >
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

### t3 · Questionário sobre a empresa

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Parte da ficha do cliente; pergunta só o que o vídeo precisa.

- **Skills:**
  - Briefing e ficha · a criar: Montar o questionário e resumir as respostas nos campos da ficha.
- **Anotações:**

  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): descrição nova, para não repetir o briefing geral do Onboarding.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Briefing e ficha (a criar)
  > Objetivo: Montar o questionário e resumir as respostas nos campos da ficha.
  > Papel: Entrevistador: transforma respostas soltas em ficha organizada.
  > Lê do banco: Respostas do cliente; ficha atual.
  > Pode: Montar perguntas; resumir respostas.
  > Não pode: Inventar dado que o cliente não disse.
  > Roteiro: 1) Montar o questionário (só o que falta na ficha). 2) Ler as respostas. 3) Resumir em público, posicionamento, tom de voz e objetivos.
  > Para quando: Resposta ambígua: anota a dúvida para o ponto.
  > Pronto se: Cada campo com a resposta de onde saiu.
  > Grava no banco: Campos da ficha.
  > Contexto: novo

### t4 · Escrever o roteiro

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > A IA ajuda com a primeira versão.

- **Skills:**
  - Roteiro de vídeo · a criar: Escrever o roteiro do vídeo a partir do material e do questionário.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Roteiro de vídeo (a criar)
  > Objetivo: Escrever o roteiro do vídeo a partir do material e do questionário.
  > Papel: Roteirista de vídeo institucional.
  > Lê do banco: Material da clínica, questionário, ficha.
  > Pode: Escrever falas e cenas, dizer se é vídeo A ou B.
  > Não pode: Prometer resultado médico.
  > Roteiro: 1) Ler material e questionário. 2) Definir tipo A ou B. 3) Escrever cenas e falas.
  > Para quando: Para no ponto 'Roteiro aprovado'.
  > Pronto se: Tipo definido; Duração estimada.
  > Grava no banco: Roteiro.
  > Contexto: novo

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): nome novo (antes 'Vídeo: começo comum'), ponto 'Roteiro aprovado' e skill Prompt de imagem.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Preparação do serviço (comum a todos) [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): saíram daqui “Roteiro aprovado” [itens: Roteiro aprovado pelo cliente, Definido se o vídeo é A (pessoas falando) ou B (organizacional)]. A aprovação do roteiro pelo cliente agora é a “Avaliação do cliente”; mudança pedida vira “Alteração do roteiro”. O item “Definido se o vídeo é A ou B” ficou como anotação: depois da aprovação, começam a Captação (A) e a Edição B, e o que não se aplica é dispensado, como já era.
