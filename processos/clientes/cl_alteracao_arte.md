# Alteração de arte

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `cl_alteracao_arte`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Produção janeiro
- **Origem:** Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio)
- **Criado em:** 2026-12-23T07:40:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Faz as mudanças pedidas pelo cliente num post ou numa peça gráfica e gera a versão nova.

- **Recebe:**
  - pedido de mudança (chave: pedido, obrigatoria: sim, tipo: texto_longo)
  - versão anterior (chave: versao_anterior, obrigatoria: não, tipo: arquivo)
- **Resultados possíveis:** pronto
- **Blocos:** Grade de social media, Lego de post, Mockup de identidade, Peça gráfica avulsa

## Etapas (1)

### t1 · Fazer as mudanças pedidas

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Ajusta a arte no Figma conforme o pedido do cliente e exporta a versão nova.

- **Recebe:**
  - pedido de mudança (chave: pedido_de_mudanca, de: recebe, valor: pedido)
  - versão anterior (chave: versao_anterior, de: recebe, valor: versao_anterior)
- **Entrega:**
  - nova versão (chave: nova_versao, tipo: arquivo)

## Anotações do processo

Mudado em 23/12/2026 (toda aprovação do cliente vira processo próprio): processo criado para seguir a regra. Rascunho mínimo, para você completar.
