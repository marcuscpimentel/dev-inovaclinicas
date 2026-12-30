# Escolher template no acervo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `esc_template`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Antes de criar uma peça, procura no Acervo de uso um template que sirva. Criar do zero é exceção, com motivo. Até o primeiro asset reproduzido (previsto para março), quase sempre termina em “criar do zero”.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: não, tipo: referencia)
  - peça a criar (item da agenda ou do calendário) (chave: peca_a_criar, obrigatoria: sim, tipo: json)
- **Resultados possíveis:** pronto
- **entrega_de:** pA
- **Memória:** lê a parte “memória da marca”
- **Blocos:** Grade de social media, Lego de post, Mockup de identidade

## Etapas (4)

### t1 · Template enviado por você?

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Se você já tem um template em mente, manda; o processo pula para o registro do uso. Se não, deixe em branco.

- **Entrega:**
  - template enviado (chave: template_enviado, tipo: link)

### t2 · Pré-selecionar candidatos

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Leia só o texto das fichas de uso do Acervo de uso e escolha 3 ou 4 que servem para esta clínica e esta peça, pensando em estilo, clima, cores, nicho e no que dá para adaptar. Evite o que foi usado em posts próximos e prefira o pouco usado (rodízio). Só então olhe as prévias dos candidatos. Diga qual escolheria e por quê, comparando com os outros. Quando nenhum serve, diga por que vale criar do zero.

- **Recebe:**
  - peça a criar (chave: peca_a_criar, de: recebe, valor: peca_a_criar)
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
- **Entrega:**
  - candidatos com prévia e motivo (chave: candidatos, tipo: lista)
  - qual escolheria e por quê (chave: recomendacao, tipo: texto_longo)

### pA · Escolher

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Escolha um dos candidatos ou “criar do zero”, com o motivo.

- **Confere as etapas:** t2
- **Entrega:**
  - template escolhido ou criar do zero (chave: template, tipo: json)

### t3 · Registrar o uso

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Anota no asset escolhido que ele foi usado, quando e em qual peça. É o único lugar que registra uso, para a contagem não ficar errada.

- **Recebe:**
  - template (chave: template, de: etapa, valor: pA.template)
- **Entrega:**
  - uso registrado (chave: uso_registrado, tipo: sim_nao)
- **Função:** gravar

## Anotações do processo

Ata 32, 34, 35, 36, 72, 81. [Pendência] Ata 115: onde fica o Acervo de uso é da frente 4.

Fase 1 concluída em 29/12/2026.
