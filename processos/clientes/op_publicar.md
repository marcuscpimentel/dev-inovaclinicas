# Publicar e registrar

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `op_publicar`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T00:30:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Publica no dia, registra o link e marca o entregável como entregue. Separado da produção porque um post pronto pode esperar na reserva.

- **Recebe:**
  - arquivos do post (chave: arquivos_do_post, obrigatoria: sim, tipo: arquivo)
  - legenda (chave: legenda, obrigatoria: sim, tipo: texto)
- **Resultados possíveis:** pronto

## Etapas (2)

### t1 · Publicar no dia marcado

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Se a aprovação do cliente estiver antiga, o sistema pede confirmação antes.

- **Recebe:**
  - arquivos do post (chave: arquivos_do_post, de: recebe, valor: arquivos_do_post)
  - legenda (chave: legenda, de: recebe, valor: legenda)
- **Conexões:**
  - `{"acoes": [], "conexao": "instagram", "grupo": "api"}`
- **Anotações:**

  > Ferramenta na versão anterior: Instagram

### t2 · Registrar o link e a descrição do visual

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > O link, a legenda e o que a imagem mostra, para o histórico de conteúdo. Ao concluir, o sistema marca o entregável como entregue.

- **Entrega:**
  - link da publicação (chave: link_da_publicacao, tipo: link)

## Anotações do processo

Antes: Post carrossel, Post estático ou Story (o post fica pronto e pode esperar na reserva até ganhar data). Depois: Resumo mensal de métricas.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Entregável ganhou data. Agora isso está em Fluxos ou em Rotinas e gatilhos.
