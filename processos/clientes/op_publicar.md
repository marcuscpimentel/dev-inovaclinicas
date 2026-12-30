# Publicar e registrar

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_publicar`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** No dia do post, entrega o arquivo final e a legenda prontos; você posta à mão ou manda ao cliente, e marca o que aconteceu. A postagem é sempre manual no MVP. Só existe na combinação do cliente real e da InovaClínicas, nunca no caso fictício.

- **Recebe:**
  - post aprovado (arquivo e legenda) (chave: post, obrigatoria: sim, tipo: json)
  - data do post (chave: data_do_post, obrigatoria: sim, tipo: data)
- **Resultados possíveis:** entregue, postado, entregue_e_postado
- **resultado_de:** {"etapa": "t3", "item": "situacao"}
- **Blocos:** Publicação do mês

## Etapas (3)

### t1 · Separar o arquivo final e a legenda

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Junta a versão aprovada do post e a legenda.

- **Recebe:**
  - post (chave: post, de: recebe, valor: post)
- **Entrega:**
  - arquivo final (chave: arquivo_final, tipo: arquivo)
  - legenda (chave: legenda, tipo: texto_longo)
- **Função:** baixar_arquivos

### t2 · Postar ou mandar ao cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > No dia do post, você posta à mão ou manda o arquivo e a legenda ao cliente. Se a aprovação estiver antiga, confirme antes.

- **Recebe:**
  - arquivo final (chave: arquivo_final, de: etapa, valor: t1.arquivo_final)
  - legenda (chave: legenda, de: etapa, valor: t1.legenda)
- **Entrega:**
  - feito em (chave: feito_em, tipo: data)

### t3 · Marcar entregue, postado ou os dois

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Marque o que aconteceu: entregue, postado ou os dois. Quando postado, guarde o link e a descrição do visual para o histórico.

- **Entrega:**
  - entregue, postado ou os dois (chave: situacao, tipo: opcao)
  - link (quando postado) (chave: link_da_publicacao, tipo: link)

## Anotações do processo

Antes: Post carrossel, Post estático ou Story (o post fica pronto e pode esperar na reserva até ganhar data). Depois: Resumo mensal de métricas.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Entregável ganhou data. Agora isso está em Fluxos ou em Rotinas e gatilhos.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): postagem sempre manual no MVP, um processo só, sem “quem publica” (decisão de 29/12 21h16–21h19); entra pela receita “Publicação”, só para cliente real e InovaClínicas (decisão de 29/12 22h02).

Fase 1 concluída em 29/12/2026.
