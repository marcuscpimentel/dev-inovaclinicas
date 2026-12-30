# Priorizar a fila

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ac_priorizar`
- **Setor:** Acervo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Põe o asset na fila da sua categoria, pela variedade.

- **Recebe:**
  - ficha de registro (chave: ficha_de_registro, obrigatoria: sim, tipo: texto_longo)
  - categoria (chave: categoria, obrigatoria: sim, tipo: opcao)
- **Resultados possíveis:** pronto
- **Blocos:** Registro

## Etapas (1)

### t1 · Priorizar pela variedade

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Ponha o asset na fila da sua categoria: um site não compete com um carrossel. Sobe o que traz algo que o Acervo de uso ainda não tem. O uso da produção não puxa a fila, para o acervo não ficar todo parecido.

- **Recebe:**
  - ficha de registro (chave: ficha_de_registro, de: recebe, valor: ficha_de_registro)
- **Entrega:**
  - prioridade na fila (chave: prioridade, tipo: numero)
  - motivo da prioridade (chave: motivo, tipo: texto)

## Anotações do processo

Ata 74, 78, 80. A aprovação fica no Registro, antes da priorização (ata 74).

Fase 1 concluída em 29/12/2026.
