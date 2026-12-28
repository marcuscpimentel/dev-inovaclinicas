# Edição de vídeo A: pessoas falando

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `sv_video_a`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** inovaclinicas-processos.md (rascunho v1)
- **Criado em:** 2026-12-17T17:50:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Fluxo de edição para vídeos com pessoas falando.

- **Resultados possíveis:** pronto

## Etapas (8)

### t1 · Transcrever tudo

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Skills:**
  - Transcrição de vídeo · a criar: Transcrever o vídeo gravado com marcação de tempo.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Transcrição de vídeo (a criar)
  > Objetivo: Transcrever o vídeo gravado com marcação de tempo.
  > Papel: Transcritor.
  > Lê do banco: Arquivos de vídeo gravados.
  > Pode: Transcrever com tempo.
  > Não pode: Editar o conteúdo da fala.
  > Roteiro: 1) Transcrever. 2) Marcar tempo de cada trecho.
  > Para quando: Áudio ruim: marca o trecho.
  > Pronto se: Transcrição completa com tempos.
  > Grava no banco: Transcrição.
  > Contexto: novo
  > Ferramentas: Ferramenta de transcrição (a definir)

### t2 · Cortar silêncios e vícios de fala

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Skills:**
  - Corte de silêncios e vícios · a criar: Marcar os trechos de silêncio e vícios de fala para cortar.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Corte de silêncios e vícios (a criar)
  > Objetivo: Marcar os trechos de silêncio e vícios de fala para cortar.
  > Papel: Pré-editor.
  > Lê do banco: Transcrição com tempos.
  > Pode: Listar cortes sugeridos.
  > Não pode: Cortar conteúdo que muda o sentido.
  > Roteiro: 1) Ler a transcrição. 2) Marcar silêncios, 'é...', repetições. 3) Gerar a lista de cortes.
  > Para quando: Dúvida se corta: deixa e anota.
  > Pronto se: Lista de cortes com tempos.
  > Grava no banco: Lista de cortes.
  > Contexto: continua
  > Ferramentas: Editor de vídeo (a definir)

### t3 · Deixar só o que será usado

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Skills:**
  - Edição de vídeo (guia) · a criar: Roteiro e checklist de edição dos vídeos A e B.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Edição de vídeo (guia) (a criar)
  > Objetivo: Roteiro e checklist de edição dos vídeos A e B.
  > Papel: Guia para você.
  > Lê do banco: Material, transcrição e cortes.
  > Roteiro: 1) A: deixar só o que será usado, aproximações, legendas. 2) B: imagens pelo roteiro, cortes, trilha e legendas. 3) Exportar por rede.
  > Pronto se: Formatos de cada rede.
  > Grava no banco: Vídeo final.

### t4 · Transições, só quando fizerem sentido

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Na maioria dos vídeos não ajudam.

- **Skills:**
  - Edição de vídeo (guia) · a criar: Roteiro e checklist de edição dos vídeos A e B.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Edição de vídeo (guia) (a criar)
  > Objetivo: Roteiro e checklist de edição dos vídeos A e B.
  > Papel: Guia para você.
  > Lê do banco: Material, transcrição e cortes.
  > Roteiro: 1) A: deixar só o que será usado, aproximações, legendas. 2) B: imagens pelo roteiro, cortes, trilha e legendas. 3) Exportar por rede.
  > Pronto se: Formatos de cada rede.
  > Grava no banco: Vídeo final.

### t5 · Aproximações e afastamentos de câmera

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Para manter a atenção.

- **Skills:**
  - Edição de vídeo (guia) · a criar: Roteiro e checklist de edição dos vídeos A e B.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Edição de vídeo (guia) (a criar)
  > Objetivo: Roteiro e checklist de edição dos vídeos A e B.
  > Papel: Guia para você.
  > Lê do banco: Material, transcrição e cortes.
  > Roteiro: 1) A: deixar só o que será usado, aproximações, legendas. 2) B: imagens pelo roteiro, cortes, trilha e legendas. 3) Exportar por rede.
  > Pronto se: Formatos de cada rede.
  > Grava no banco: Vídeo final.

### t6 · Legendas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Skills:**
  - Edição de vídeo (guia) · a criar: Roteiro e checklist de edição dos vídeos A e B.
- **Anotações:**

  > Ideia acrescentada pelo Claude no rascunho.
  >
  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Edição de vídeo (guia) (a criar)
  > Objetivo: Roteiro e checklist de edição dos vídeos A e B.
  > Papel: Guia para você.
  > Lê do banco: Material, transcrição e cortes.
  > Roteiro: 1) A: deixar só o que será usado, aproximações, legendas. 2) B: imagens pelo roteiro, cortes, trilha e legendas. 3) Exportar por rede.
  > Pronto se: Formatos de cada rede.
  > Grava no banco: Vídeo final.

### pA · Aprovação

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - Só o que será usado ficou no vídeo
  - Legendas conferidas
- **Anotações:**

  > No rascunho original: "Aprovação e exportação nos formatos de cada rede".
  > Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): foco e itens acrescentados.

### t7 · Exportação nos formatos de cada rede

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Skills:**
  - Edição de vídeo (guia) · a criar: Roteiro e checklist de edição dos vídeos A e B.
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Edição de vídeo (guia) (a criar)
  > Objetivo: Roteiro e checklist de edição dos vídeos A e B.
  > Papel: Guia para você.
  > Lê do banco: Material, transcrição e cortes.
  > Roteiro: 1) A: deixar só o que será usado, aproximações, legendas. 2) B: imagens pelo roteiro, cortes, trilha e legendas. 3) Exportar por rede.
  > Pronto se: Formatos de cada rede.
  > Grava no banco: Vídeo final.

## Anotações do processo

Mudado pelo Claude em 18/12/2026 (montagem da lista classificada): nome novo (antes 'Vídeo A: pessoas falando (criadores)'); agora começa depois da Captação do vídeo, e não direto da preparação.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava ligado a: Captação do vídeo [TI]. Agora isso está em Fluxos ou em Rotinas e gatilhos.
