# Reproduzir o asset

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ac_reproduzir`
- **Setor:** Acervo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Refaz o asset igual ao original, sem adaptar.

- **Recebe:**
  - asset (chave: asset, obrigatoria: sim, tipo: json)
  - ficha de registro (chave: ficha_de_registro, obrigatoria: sim, tipo: texto_longo)
- **Resultados possíveis:** pronto
- **Blocos:** Reprodução

## Etapas (1)

### t1 · Reproduzir

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Refaça igual ao original, sem adaptar, no Figma; sites e landing pages também em HTML. A adaptação para clientes fica na produção.

- **Recebe:**
  - asset (chave: asset, de: recebe, valor: asset)
  - ficha (chave: ficha_de_registro, de: recebe, valor: ficha_de_registro)
- **Entrega:**
  - reprodução (chave: reproducao, tipo: arquivo)

## Anotações do processo

Ata 75, 127, 129.

Fase 1 concluída em 29/12/2026.
