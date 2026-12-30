# Atualizar a memória da marca

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_registrar`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** O único processo que grava a memória da marca (a fixa: nome, logo, cores, fontes, tom de voz, posicionamento e o resto do entendimento). Não grava a estratégia de conteúdo, que é da memória estratégica. Cada marca tem a memória, sempre na versão mais atual, que todo processo lê, e o registro de alterações, que só cresce. A primeira entrada do registro é a memória inicial inteira; cada entrada seguinte traz o texto novo completo das partes que mudaram.

- **Recebe:**
  - marca (assunto: sim, chave: marca, obrigatoria: sim, tipo: referencia)
  - mudanças propostas (chave: mudancas, obrigatoria: sim, tipo: texto_longo)
  - de onde vêm as mudanças (Entendimento, Preparação, Identidade, Sistema digital, Extrair, Avaliação) (chave: origem, obrigatoria: sim, tipo: texto)
- **Resultados possíveis:** pronto
- **entrega_de:** t2
- **Memória:** grava a parte “memória da marca”; lê a parte “memória da marca”
- **Blocos:** Entrada com identidade, Entrada sem identidade, Identidade visual, Preparação do serviço

## Etapas (3)

### t1 · Preparar a nova versão da memória

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Aplica as mudanças propostas na memória da marca, reescrevendo a parte certa, sem acumular no fim e sem mexer nas partes que não mudaram. Mantém a marcação de cada informação: o que o cliente disse explicitamente e o que foi inferido. Lista as alterações propostas: uma por parte que muda, com o texto novo completo da parte, o porquê e a origem. Na primeira vez, a alteração é a memória inteira, com todas as partes. Conflito sem base clara fica marcado para você decidir.

- **Recebe:**
  - mudanças propostas (chave: mudancas, de: recebe, valor: mudancas)
  - de onde vêm (chave: origem, de: recebe, valor: origem)
  - memória da marca (chave: memoria_da_marca, de: context, valor: memoria_da_marca)
- **Entrega:**
  - nova versão da memória (chave: memoria_proposta, tipo: texto_longo)
  - alterações propostas (chave: alteracoes, tipo: lista)
- **Skills:**
  - Curadoria da memória da marca (descricao: PAPEL
Curador da memória da marca: o documento único que todo processo lê para trabalhar com esta marca. Recebe mudanças propostas e produz a nova versão da memória, limpa, coerente e sem perder nada que estava certo, mais as alterações que vão entrar no registro de alterações da marca.

O QUE A SKILL PRECISA SABER
- A estrutura da memória: quem é a marca; público; posicionamento e mensagem; personalidade e voz (com frases de exemplo); identidade visual e sistema visual; estratégia de conteúdo; preferências de trabalho do cliente (como gosta de receber, aprovar, prazos); cuidados (o que não dizer, mostrar ou usar); o que aprendemos a cada retorno, por serviço ou tipo de peça; perguntas em aberto. A estrutura serve à leitura das tarefas, não é formulário: cada parte é texto bem escrito.
- Curadoria, não acúmulo: uma informação nova entra no lugar certo e reescreve o trecho, em vez de ir para o fim. Duas coisas que dizem o mesmo viram uma. Uma que contradiz a outra só troca se a mudança proposta tiver base; senão, as duas ficam marcadas como conflito para você decidir.
- A marcação de cada informação: [Informação do cliente] (dita explicitamente por ele, com a origem), [Hipótese] (inferida por nós ou pela IA; "confirmada pelo cliente em tal data" quando ele confirmou), [Pendência]. A marcação nunca se perde na reescrita.
- Melhoria contínua: o que não foi contradito pela mudança fica igual, palavra por palavra. Nada de reescrever por estilo.
- O modelo de arquivos: cada marca tem só dois arquivos. A memória, sempre na versão mais atual (não se guardam versões antigas). E o registro de alterações, um arquivo único que só cresce, com tudo o que mudou desde sempre. A primeira entrada é a memória inicial inteira; cada entrada seguinte traz, para cada parte que mudou, o texto novo completo da parte. Para ver a memória de uma data passada, basta pegar, em cada parte, o último texto registrado até aquela data. Por isso a unidade de mudança é a parte inteira: nunca um pedaço solto ou um resumo do que mudou.
- Escrever para quem vai usar: a memória é lida por todas as skills dos trabalhos. Clareza e precisão importam mais que elegância; o tamanho é o necessário, sem repetição.

COMO RACIOCINA (ROTEIRO)
1. Ler a memória atual inteira e as mudanças propostas, com a origem delas.
2. Para cada mudança: em que parte ela entra, o que ela substitui ou complementa, e se conflita com algo.
3. Escrever a nova versão aplicando só o necessário.
4. Conferir: o que não estava nas mudanças ficou idêntico? A marcação está em tudo?
5. Listar as alterações propostas: uma por parte que muda, com o texto novo completo da parte, o porquê e a origem (ex.: "Avaliação do cliente do post de 12/01").
6. Na primeira vez (memória vazia, vinda do Entendimento da marca), montar a memória inteira a partir do entendimento aprovado. A alteração proposta é a memória completa, com todas as partes.

LÊ
A memória atual da marca, as mudanças propostas e de onde vieram.

ENTREGA
A nova versão da memória e as alterações propostas.

PRONTO SE
- Cada mudança proposta foi aplicada ou marcada como conflito.
- O que não mudou está idêntico.
- Tudo está marcado (cliente disse / inferido / pendência).
- Cada alteração traz a parte inteira com o texto novo, o porquê e a origem.

NÃO PODE
- Gravar: quem grava é a etapa depois do seu ponto.
- Acrescentar informação que não está nas mudanças propostas.
- Apagar ou suavizar algo sem uma mudança que justifique.

PARA QUANDO
Conflito entre a mudança e o que a memória diz, sem base clara para escolher: não escolhe; marca o conflito para você decidir no ponto.

ARQUIVOS DE APOIO A CRIAR
- Uma memória de marca exemplar, de um cliente real, com a estrutura completa.
- Exemplos de mudanças bem e mal aplicadas (acúmulo no fim, perda de marcação, reescrita desnecessária).

COMO MELHORA
O que você recusa ou edita no ponto "Aprovar as mudanças na memória" vira proposta de melhoria da skill.)
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **Conexões:**
  - `{"acoes": ["ler"], "conexao": "marca", "grupo": "tabelas"}`

### pA · Aprovar as mudanças na memória

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Instruções:**

  > Decida item por item, pela lista de alterações propostas: aprovar, aprovar com edição ou recusar. Para cada uma, a tela mostra a parte como está hoje e como vai ficar; essa comparação é só para você decidir e não vai para o registro. Os conflitos marcados pelo Claude são decisão sua.

- **Confere as etapas:** t1
- **Itens a conferir:**
  - Cada mudança tem base na origem
  - Nada do que estava certo foi apagado ou reescrito à toa
  - A marcação (cliente disse / inferido) está certa
  - Os conflitos foram decididos
- **Entrega:**
  - decisões por item (chave: decisoes, tipo: lista)
- **decide_por_item:** `{"exige_motivo": ["recusar"], "lista": "alteracoes", "opcoes": ["aprovar", "aprovar_editado", "recusar"]}`

### t2 · Fechar a versão aprovada e gravar

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Aplica as suas decisões: tira as recusadas, põe as suas edições e não muda mais nada. A memória é substituída pela versão aprovada; as alterações aprovadas são acrescentadas no fim do registro de alterações da marca, que nunca é reescrito.

- **Recebe:**
  - nova versão da memória (chave: memoria_proposta, de: etapa, valor: t1.memoria_proposta)
  - alterações propostas (chave: alteracoes, de: etapa, valor: t1.alteracoes)
  - decisões por item (chave: decisoes, de: etapa, valor: pA.decisoes)
- **Entrega:**
  - memória da marca (chave: memoria, tipo: texto_longo)
  - alterações aprovadas (chave: alteracoes_aprovadas, tipo: lista)
- **Skills:**
  - Fechamento da versão aprovada (descricao: PAPEL
Quem fecha a versão aprovada da memória depois da sua decisão, item por item.

O QUE A SKILL PRECISA SABER
- Aplicar exatamente as suas decisões: mudança aprovada fica; aprovada com edição entra com o seu texto; recusada sai, e o trecho volta a ser o da memória anterior.
- Manter o resto idêntico à versão que você viu no ponto.

ROTEIRO
1. Ler a versão proposta, o registro das alterações e as suas decisões.
2. Desfazer as recusadas e aplicar as edições.
3. Separar as alterações aprovadas, com a data e "aprovado por você", para serem acrescentadas no fim do registro de alterações da marca. O registro nunca é reescrito, só cresce.

PRONTO SE
- A versão final é a proposta menos as recusadas, mais as suas edições, e nada além disso.

NÃO PODE
- Mudar qualquer outra coisa.)
- **Contexto:** continua
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Conexões:**
  - `{"acoes": ["gravar"], "conexao": "marca", "grupo": "tabelas"}`
- **Efeitos:**
  - `{"faz": "gravar_context", "parte": "memoria_da_marca", "valor": "memoria"}`

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.

23/12/2026: virou “Atualizar a memória da marca” (antes “Registrar o entendimento na ficha da marca”). A memória é única por marca; as mudanças ficam num controle de alterações separado, que as tarefas não leem.

23/12/2026: modelo de arquivos no estilo Delta: só a memória atual (sem versões guardadas) e um registro de alterações único por marca, que só cresce. Ajuste: o registro não guarda o “antes”. A primeira entrada é a memória inicial inteira; cada entrada seguinte traz o texto novo completo das partes que mudaram.

Alteração de 30/12/2026 (frente 2, rascunho aprovado pelo Marcus): dono da parte “memória da marca” do context; recebe mudanças de várias origens, cada uma com a origem; grava pelo context, depois do ponto “Aprovar as mudanças na memória”.

Fase 1 concluída em 29/12/2026.
