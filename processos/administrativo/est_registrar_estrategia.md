# Registrar a estratégia na ficha da marca

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `est_registrar_estrategia`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Mudado em 23/12/2026
- **Criado em:** 2026-12-23T21:30:00.000Z · **Atualizado em:** 2026-12-23T21:30:00.000Z

**Descrição:** Guarda na ficha da marca a estratégia de conteúdo aprovada pelo cliente.

- **Recebe:**
  - estratégia de conteúdo (chave: estrategia_de_conteudo, obrigatoria: sim, tipo: texto_longo)
- **Resultados possíveis:** pronto

## Etapas (1)

### t5 · Registrar a estratégia na ficha da marca

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Recebe:**
  - estratégia de conteúdo (chave: estrategia_de_conteudo, de: recebe, valor: estrategia_de_conteudo)
- **Entrega:**
  - estratégia de conteúdo (chave: estrategia_de_conteudo, tipo: texto)
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "pilar", "grupo": "tabelas"}`
- **Efeitos:**
  - `{"campo": "(tipos, pilares e regras)", "faz": "gravar", "tabela": "pilar", "valor": "estrategia_de_conteudo"}`

## Anotações do processo

Mudado em 23/12/2026: era a última etapa da Estratégia de conteúdo; virou processo próprio porque só acontece depois da aprovação do cliente.
