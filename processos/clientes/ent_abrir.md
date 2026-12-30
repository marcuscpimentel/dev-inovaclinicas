# Abrir o cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_abrir`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Prepara a casa de um cliente novo, só no primeiro contrato: a pasta do cliente e a memória da marca em branco. Termina com você dizendo se ele já tem identidade visual, o que decide o bloco de entrada.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
- **Resultados possíveis:** com_identidade, sem_identidade
- **entrega_de:** t2
- **resultado_de:** {"etapa": "pA", "item": "resposta"}
- **Blocos:** Abrir o cliente

## Etapas (3)

### t1 · Criar as pastas do cliente no Drive

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Cria a estrutura de pastas do cliente pelo modelo de pastas da agência.

- **Recebe:**
  - cliente (chave: cliente, de: recebe, valor: cliente)
- **Entrega:**
  - pasta do cliente (chave: pasta_do_cliente, tipo: link)
- **Conexões:**
  - `{"acoes": ["criar_pasta"], "conexao": "drive", "grupo": "arquivos"}`
- **Função:** criar_pastas
- **Funções:**
  - `{"funcao": "criar_pastas", "momento": "durante", "obrigatoria": true, "parametros": [{"nome": "modelo", "origem": "fixo", "valor": "pastas do cliente"}, {"nome": "cliente", "origem": "do_processo", "valor": "{{recebe.cliente}}"}], "se_vazio": "avisar"}`

### t2 · Abrir a memória da marca

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Cria a memória da marca em branco, ligada ao cliente, com o nome e o link da pasta. Quem preenche é o Atualizar a memória da marca, depois do Entendimento.

- **Recebe:**
  - cliente (chave: cliente, de: recebe, valor: cliente)
  - pasta do cliente (chave: pasta_do_cliente, de: etapa, valor: t1.pasta_do_cliente)
- **Entrega:**
  - marca (chave: marca, tipo: referencia)
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "marca", "grupo": "tabelas"}`
- **Função:** gravar
- **Efeitos:**
  - `{"campo": "cliente, nome", "faz": "gravar", "tabela": "marca", "valor": "cliente"}`

### pA · Tem identidade visual?

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Olhe o que o cliente já tem. Se ele já tem logo, cores e fontes, escolha “com identidade”, mesmo que vá contratar uma identidade nova: o questionário com identidade pergunta o que ele quer manter e o que quer mudar. A resposta decide o bloco de entrada (Entrada com identidade ou Entrada sem identidade). No caso fictício, a resposta é sempre “sem identidade”.

- **Confere as etapas:** t1
- **Itens a conferir:**
  - Pasta do cliente criada e link guardado
  - Memória da marca aberta
- **Entrega:**
  - tem identidade visual (chave: resposta, tipo: opcao)

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): roda só no primeiro contrato, antes do Onboarding; saíram “Registrar os acessos do cliente” e “Cadastrar o cliente nas ferramentas internas” (decisão de 29/12 21h41); a subpasta do contrato agora é do Onboarding.

Fase 1 concluída em 23/12/2026.
