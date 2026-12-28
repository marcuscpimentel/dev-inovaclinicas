# Alteração da estratégia

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `cl_alteracao_estrategia`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Mudado em 23/12/2026
- **Criado em:** 2026-12-23T21:30:00.000Z · **Atualizado em:** 2026-12-23T21:30:00.000Z

**Descrição:** Faz as mudanças pedidas pelo cliente na estratégia de conteúdo.

- **Recebe:**
  - pedido de mudança (chave: pedido, obrigatoria: sim, tipo: texto_longo)
  - versão anterior (chave: versao_anterior, obrigatoria: não, tipo: texto_longo)
- **Resultados possíveis:** pronto

## Etapas (1)

### t1 · Fazer as mudanças pedidas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Ajusta a estratégia conforme o pedido do cliente.

- **Recebe:**
  - pedido de mudança (chave: pedido_de_mudanca, de: recebe, valor: pedido)
  - versão anterior (chave: versao_anterior, de: recebe, valor: versao_anterior)
- **Entrega:**
  - nova versão (chave: nova_versao, tipo: texto_longo)

## Anotações do processo

Mudado em 23/12/2026: processo criado. Rascunho mínimo, para você completar.
