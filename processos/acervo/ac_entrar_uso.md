# Entrar no Acervo de uso

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ac_entrar_uso`
- **Setor:** Acervo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Escreve a ficha de uso da peça pronta, uma vez só. O mesmo processo na Reprodução e nas Peças do caso.

- **Recebe:**
  - peça pronta (chave: peca, obrigatoria: sim, tipo: arquivo)
  - origem (comprado, gratuito, feito pelo Marcus, feito pela InovaClínicas, caso) (chave: origem, obrigatoria: não, tipo: texto)
- **Resultados possíveis:** pronto
- **Blocos:** Peças do caso, Reprodução

## Etapas (1)

### t1 · Escrever a ficha de uso

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Olhe a peça pronta uma vez e escreva a ficha de uso: estilo e clima, cores e tipos, para que clínicas e situações serve, o que dá para adaptar, a prévia e o uso começando em zero.

- **Recebe:**
  - peça (chave: peca, de: recebe, valor: peca)
- **Entrega:**
  - ficha de uso (chave: ficha_de_uso, tipo: texto_longo)
  - prévia (chave: previa, tipo: arquivo)

## Anotações do processo

Ata 72, 77.

Fase 1 concluída em 29/12/2026.
