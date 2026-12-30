# Revisão do acervo

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ac_revisao`
- **Setor:** Acervo
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 30/12/2026 (frente 2, rascunho aprovado pelo Marcus em 30/12 01h47)
- **Criado em:** 2026-12-30T02:00:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** A cada 3 meses, junto com a estratégia da agência, propõe aposentar o que não é usado. Aposentado não é apagado e pode voltar.

- **Resultados possíveis:** pronto
- **entrega_de:** pA
- **Memória:** lê a parte “estratégia de marketing”
- **Blocos:** Revisão do acervo

## Etapas (2)

### t1 · Propor o que aposentar

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Proponha aposentar o que nunca é escolhido, sempre fica de fora ou não casa mais com a estratégia ou a identidade. Cada asset do Acervo de uso fica ativo, em observação ou aposentado.

- **Recebe:**
  - estratégia de marketing (chave: estrategia_de_marketing, de: context, valor: estrategia_de_marketing)
- **Entrega:**
  - propostas de aposentar (chave: propostas, tipo: lista)

### pA · Aprovar

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Aprove o que se aposenta.

- **Confere as etapas:** t1
- **Entrega:**
  - aposentados (chave: aposentados, tipo: lista)

## Anotações do processo

Ata 82.

Fase 1 concluída em 29/12/2026.
