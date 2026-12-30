# Registrar o asset

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ac_registrar`
- **Setor:** Acervo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Registra um asset que chegou: a IA analisa, avalia se casa com a InovaClínicas e escreve a ficha de registro; você aprova.

- **Recebe:**
  - asset (arquivo ou link) (chave: asset, obrigatoria: sim, tipo: json)
- **Resultados possíveis:** pronto
- **entrega_de:** t2
- **Blocos:** Registro

## Etapas (3)

### t1 · Receber o asset

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O arquivo ou link, no formato em que chegou: Figma, Canva, HTML, imagem, PDF, vídeo ou link de site.

- **Entrega:**
  - asset recebido (chave: asset, tipo: json)

### t2 · Analisar e escrever a ficha de registro

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Olhe o asset com cuidado e diga a categoria (site, landing page, post, carrossel, story, papelaria, identidade visual, elementos, vídeo), o papel na empresa (base de serviço, marketing próprio, biblioteca interna, referência de padrão), como reproduzir e o esforço. Avalie se casa com o estilo e o público da InovaClínicas; o que não casa fica fora, com o motivo.

- **Recebe:**
  - asset (chave: asset, de: etapa, valor: t1.asset)
- **Entrega:**
  - ficha de registro (chave: ficha_de_registro, tipo: texto_longo)
  - categoria (chave: categoria, tipo: opcao)
  - casa com a InovaClínicas (chave: casa, tipo: sim_nao)

### pA · Aprovar o registro

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Aprove a ficha de registro, ou deixe o asset fora com o motivo.

- **Confere as etapas:** t2
- **Entrega:**
  - registro aprovado (chave: registro_aprovado, tipo: sim_nao)

## Anotações do processo

Ata 34, 72, 79, 127, 128.

Fase 1 concluída em 29/12/2026.
