# Teste de fidelidade

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ac_fidelidade`
- **Setor:** Acervo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Compara original e reprodução, corrige e testa de novo; depois de três voltas sem chegar lá, vai para você.

- **Recebe:**
  - original (chave: asset, obrigatoria: sim, tipo: json)
  - reprodução (chave: reproducao, obrigatoria: sim, tipo: arquivo)
- **Resultados possíveis:** pronto
- **entrega_de:** t1
- **Blocos:** Reprodução

## Etapas (2)

### t1 · Comparar e corrigir

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Compare original e reprodução nas mesmas medidas (sites no celular e no computador), com a comparação automática dos pixels e a sua leitura. Corrija e teste de novo, até três voltas.

- **Recebe:**
  - reprodução (chave: reproducao, de: recebe, valor: reproducao)
- **Entrega:**
  - fidelidade ao original (chave: fidelidade, tipo: texto)
  - voltas feitas (chave: voltas, tipo: numero)
- **tentativas:** `3`

### pA · Conferir a fidelidade

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Só quando três voltas não chegaram lá: decida se aceita, corrige à mão ou descarta.

- **Confere as etapas:** t1
- **Entrega:**
  - decisão (chave: decisao, tipo: opcao)

## Anotações do processo

Ata 75, 131. Resultado no campo “Fidelidade ao original”.

Fase 1 concluída em 29/12/2026.
