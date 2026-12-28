# Correção de tarefa que falhou

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `mel_correcao_falha`
- **Setor:** Administrativo
- **Situação:** rascunhando
- **Versão:** 1
- **Revisão (caminho da frente 2):** ainda não passou pelo caminho de revisão
- **Origem:** Lista classificada do InovaClínicas (18/12/2026)
- **Criado em:** 2026-12-19T01:10:00.000Z · **Atualizado em:** 2026-12-23T03:00:00.000Z

**Descrição:** Quando uma tarefa esgota as tentativas, investiga e corrige a causa.

- **Resultados possíveis:** pronto

## Etapas (3)

### t1 · Investigar a causa

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Lê as execuções que falharam e o motivo de cada uma; aponta onde está o problema, com evidência.

- **Skills:**
  - Diagnóstico de falha · a criar: Achar a causa de uma tarefa que falhou, com evidência.
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Anotações:**

  > — Skill desta etapa (rascunho de 19/12/2026, para criar depois) —
  > SKILL Diagnóstico de falha (a criar)
  > Objetivo: Achar a causa de uma tarefa que falhou, com evidência.
  > Papel: Investigador.
  > Lê do banco: Execuções que falharam e motivos.
  > Pode: Apontar a causa.
  > Não pode: Corrigir sozinho.
  > Roteiro: 1) Ler as falhas. 2) Achar a causa. 3) Propor a correção.
  > Para quando: Para no ponto 'Aprovar a correção'.
  > Pronto se: Causa com evidência.
  > Grava no banco: Diagnóstico.
  > Contexto: novo

### pA · Aprovar a correção

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t1
- **Itens a conferir:**
  - Causa com evidência
  - Se a correção mexe numa skill, ela passa por aqui

### t2 · Aplicar a correção e refazer a tarefa

- **Tipo:** Etapa
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Corrigir o dado, a skill ou o Modelo, e refazer a tarefa que falhou.


## Anotações do processo

Só começa se você configurar o acontecimento 'tarefa falhou' para disparar este processo. Sem isso, a tarefa que falha segue para você como manual. Specs: ARQUITETURA §9, D-054.

Conversão para o formato do m-hbos 2.0 (23/12/2026): na versão anterior, o processo começava quando acontecia: Tarefa falhou. Agora isso está em Fluxos ou em Rotinas e gatilhos.
