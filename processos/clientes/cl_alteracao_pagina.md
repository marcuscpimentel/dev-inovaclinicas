# Alteração de página

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `cl_alteracao_pagina`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio)
- **Criado em:** 2026-12-23T07:40:00.000Z · **Atualizado em:** 2026-12-23T07:40:00.000Z

**Descrição:** Faz as mudanças pedidas pelo cliente num site ou numa landing page.

- **Recebe:**
  - pedido de mudança (chave: pedido, obrigatoria: sim, tipo: texto_longo)
  - versão anterior (chave: versao_anterior, obrigatoria: não, tipo: link)
- **Resultados possíveis:** pronto

## Etapas (1)

### t1 · Fazer as mudanças pedidas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Ajusta a página conforme o pedido do cliente. Vem da parte “ajustes” de “Ajustes e publicação”.

- **Recebe:**
  - pedido de mudança (chave: pedido_de_mudanca, de: recebe, valor: pedido)
  - versão anterior (chave: versao_anterior, de: recebe, valor: versao_anterior)
- **Entrega:**
  - nova versão (chave: nova_versao, tipo: link)

## Anotações do processo

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): processo criado para seguir a regra. Rascunho mínimo, para você completar.
