# Abrir o cliente

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_abrir`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** etapa 1 (entrevista) em 23/12/2026
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-23T23:00:00.000Z

**Descrição:** Prepara a casa para um cliente novo: pastas, ficha da marca, acessos e cadastro. Termina com você dizendo se ele já tem identidade visual, para o sistema mandar o questionário certo.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - contrato (chave: contrato, obrigatoria: não, tipo: referencia)
- **Resultados possíveis:** com_identidade, sem_identidade
- **entrega_de:** t2
- **resultado_de:** {"etapa": "pA", "item": "resposta"}

## Etapas (5)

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

### t2 · Criar a ficha da marca

- **Tipo:** Etapa
- **Quem faz:** função automática
- **Instruções:**

  > Cria a ficha da marca em branco, ligada ao cliente, com o nome e o link da pasta. O resto é preenchido depois do entendimento da marca.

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

### t3 · Registrar os acessos do cliente

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Que acessos existem e onde ficam: redes sociais, Drive, Figma, site, domínio. Só onde estão e com quem falar; nunca a senha.

- **Entrega:**
  - acessos e onde ficam (chave: acessos, tipo: lista)

### t4 · Cadastrar o cliente nas ferramentas internas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Figma, gerenciador de redes e o que mais a agência usar para este cliente.

- **Entrega:**
  - cadastro feito (chave: cadastro_feito, tipo: sim_nao)

### pA · Tem identidade visual?

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Olhe o que o cliente já tem. Se ele já tem logo, cores e fontes, escolha “com identidade”, mesmo que vá contratar uma identidade nova: o questionário com identidade pergunta o que ele quer manter e o que quer mudar.

- **Confere as etapas:** t1, t3
- **Itens a conferir:**
  - Pastas criadas e link guardado
  - Acessos registrados, sem senha
  - Ficha da marca criada
- **Entrega:**
  - tem identidade visual (chave: resposta, tipo: opcao)

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.
