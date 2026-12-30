# Entendimento da marca

> Cópia de segurança. A casa destes processos é o artefato "Processos da agência". Não edite aqui: mude no artefato e gere uma cópia nova.

- **Código:** `ent_entendimento`
- **Setor:** Clientes
- **Situação:** rascunhando
- **Versão:** 1
- **Tags:** Fase 1 concluída, Produção janeiro
- **Origem:** Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa)
- **Criado em:** 2026-12-23T21:45:00.000Z · **Atualizado em:** 2026-12-30T02:00:00.000Z

**Descrição:** Você com a IA transforma as respostas num entendimento claro da marca e prepara a apresentação para o cliente validar.

- **Recebe:**
  - cliente (assunto: sim, chave: cliente, obrigatoria: sim, tipo: referencia)
  - marca (chave: marca, obrigatoria: sim, tipo: referencia)
  - respostas do questionário (chave: respostas, obrigatoria: sim, tipo: json)
  - exemplos de que gosta (chave: exemplos, obrigatoria: não, tipo: lista)
  - arquivos da identidade (chave: arquivos_da_identidade, obrigatoria: não, tipo: arquivo)
- **Resultados possíveis:** pronto
- **entrega_de:** t4
- **Memória:** manda mudanças para a parte “memória da marca”
- **Blocos:** Entrada com identidade, Entrada sem identidade

## Etapas (6)

### t1 · Ler e mapear o material do cliente

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo: ter tudo o que o cliente disse e mostrou organizado e marcado, antes de qualquer interpretação.
  >
  > Leia tudo: as respostas do questionário, os exemplos que ele mandou e, se houver, os arquivos da identidade. Nada fica de fora por parecer pouco importante.
  >
  > 1. Organize por tema: o negócio, quem ele atende, concorrência, personalidade, como fala, objetivos, identidade. Em cada tema, o que o cliente disse vai marcado [Informação do cliente], com as palavras dele quando elas importam. Interpretação nossa, nesta etapa, fica no mínimo e vai marcada [Hipótese].
  > 2. Exemplos e identidade: descreva o que eles mostram de fato (cores, tipografia, tipo de imagem, composição, tom dos textos, formatos) e compare com o que o cliente disse gostar. Quando o que ele diz e o que ele mostra não batem, isso é um achado: anote.
  > 3. Tensões: onde as respostas puxam para lados diferentes. Ex.: quer parecer exclusivo e cita preço baixo como diferencial; diz que o público é jovem e mostra referências de marcas tradicionais. Cite as duas pontas de cada tensão.
  > 4. Vazios: o que ficou genérico demais para orientar o trabalho (ex.: "qualidade", "atendimento humanizado", sem dizer o que é na prática) e o que não foi respondido. Marque [Pendência] e diga por que faz falta.
  >
  > Não resuma por resumir: quem não leu o questionário precisa entender o cliente por este mapa, sem perder nuance.

- **Recebe:**
  - respostas do questionário (chave: respostas, de: recebe, valor: respostas)
  - exemplos de que gosta (chave: exemplos, de: recebe, valor: exemplos)
  - arquivos da identidade (chave: arquivos_da_identidade, de: recebe, valor: arquivos_da_identidade)
- **Entrega:**
  - mapa do material do cliente (chave: resumo_por_tema, tipo: texto_longo)
  - tensões, vazios e lacunas (chave: lacunas, tipo: lista)
- **Skills:**
  - Mapa do material do cliente (descricao: PAPEL
Analista de marca que recebe o material bruto do cliente e o transforma num mapa confiável, sem interpretar antes da hora. É a base de tudo o que vem depois: se o mapa perde nuance, a análise inteira fica rasa.

O QUE A SKILL PRECISA SABER
- Ler questionário de marca como um estrategista lê entrevista: separar o que a pessoa afirma, o que ela deseja e o que ela evita dizer. Respostas curtas e vagas também são dado.
- Ler material visual (exemplos, identidade atual) com vocabulário de design: paleta e contraste, família e peso tipográfico, tipo e tratamento de imagem, grid e respiro, densidade de texto, formatos. Saber descrever o que se vê sem adjetivo vazio.
- Reconhecer tensões típicas de marca: desejo de posicionamento x preço praticado, público desejado x público real, personalidade declarada x exemplos escolhidos, "queremos ser diferentes" x referências iguais ao setor.
- Reconhecer respostas-clichê do setor ("qualidade", "atendimento humanizado", "excelência") e tratá-las como vazio a investigar, não como informação.

COMO RACIOCINA (ROTEIRO)
1. Ler tudo uma vez sem anotar, para entender o todo.
2. Organizar por tema: negócio, oferta, público, concorrência, personalidade, voz, objetivos, identidade, restrições.
3. Marcar cada item: [Informação do cliente] com a fonte (pergunta, arquivo, exemplo) e as palavras dele quando importam; [Hipótese] só quando inevitável, curta e com o porquê.
4. Cruzar o que ele diz com o que ele mostra e registrar onde não bate.
5. Listar as tensões, cada uma com as duas pontas citadas.
6. Listar os vazios: o que ficou genérico ou não foi respondido, marcado [Pendência], com o motivo de fazer falta para o trabalho.

LÊ
Respostas do questionário, exemplos que o cliente mandou, arquivos da identidade (se houver), ficha da marca (para saber o que já existe).

ENTREGA E GRAVA
O mapa do material, por tema e marcado; a lista de tensões, vazios e lacunas.

PRONTO SE
- Todo trecho relevante do material aparece no mapa, com a fonte.
- Nada inferido aparece como dito pelo cliente.
- Tensões e vazios vêm com a explicação de por que importam.

NÃO PODE
- Concluir posicionamento, tom ou direção visual: isso é da análise.
- Completar lacuna com suposição sem marcar.
- Corrigir ou "melhorar" as palavras do cliente.

PARA QUANDO
Se o material está tão incompleto que não dá para mapear (ex.: questionário pela metade), para e avisa, dizendo o que falta.

ARQUIVOS DE APOIO A CRIAR
- Glossário de vocabulário visual para descrever exemplos.
- Catálogo de tensões e clichês comuns por setor (saúde, estética, serviços, varejo), com exemplos.
- Um mapa exemplar, feito a partir de um cliente real, mostrando o nível de detalhe esperado.

COMO MELHORA
Lê os aprendizados ativos sobre esta etapa. O que você corrigir no ponto "Conferir se entendemos a marca" (ex.: "deixou passar a contradição sobre preço") vira proposta de melhoria da skill.)
- **Contexto:** novo
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}

### t2 · Analisar o mercado e os concorrentes

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo: entender em que território a marca disputa atenção e onde ela pode ser diferente de verdade.
  >
  > Parta dos concorrentes e das referências que o cliente citou. Olhe o que é público: perfis, site, anúncios, comentários dos clientes deles.
  >
  > 1. Para cada concorrente: o que promete, para quem fala, como fala, como se mostra visualmente, que conteúdo publica e o que parece dar resultado. Fatos com a fonte, marcados [Informação]. Leitura nossa marcada [Hipótese].
  > 2. O padrão do setor: o que todo mundo diz e mostra igual, os clichês de texto e de imagem. É o que a marca deve evitar para não sumir no meio.
  > 3. Os espaços livres: promessas, tons ou públicos que ninguém ocupa bem e que combinam com o que o cliente é (pelo mapa da etapa anterior). Cada espaço com o porquê.
  > 4. As referências que não são concorrentes: o que exatamente o cliente admira nelas e o que disso faz sentido trazer para a marca.
  >
  > Seja específico. "Os concorrentes usam fotos de banco de imagem e legendas longas e técnicas" serve. "O mercado é competitivo" não serve.

- **Recebe:**
  - resumo por tema (chave: resumo_por_tema, de: etapa, valor: t1.resumo_por_tema)
- **Entrega:**
  - análise do mercado (chave: notas_do_mercado, tipo: texto_longo)
- **Skills:**
  - Análise de mercado e concorrentes (descricao: PAPEL
Analista de mercado e de comunicação que entende em que território a marca disputa atenção e onde ela pode ser diferente de verdade.

O QUE A SKILL PRECISA SABER
- Ler uma marca pelo que ela publica: promessa central, público pretendido, tom, linguagem visual, formatos, frequência, o que gera resposta (comentários, salvamentos, perguntas).
- Separar sinal de ruído: número de seguidores não é resultado; comentários reais e perguntas de clientes são.
- Mapear o "padrão do setor": as promessas, palavras, cores e imagens que todo mundo repete. Esse padrão é o que torna as marcas invisíveis.
- Achar espaço livre: promessas, tons ou públicos que ninguém ocupa bem e que combinam com o que o cliente é e consegue sustentar. Espaço que o cliente não sustenta não serve.
- Ler referências que não são concorrentes: o que exatamente o cliente admira nelas (ritmo, honestidade, sofisticação, humor) e o que disso é transferível.

COMO RACIOCINA (ROTEIRO)
1. Partir dos concorrentes e referências citados no mapa. Se o cliente não citou concorrentes, levantar os 3 a 5 mais visíveis da mesma praça e do mesmo serviço, e marcar que foram escolhidos por nós.
2. Para cada um, ficha curta e comparável: promete, para quem, como fala, como se mostra, o que publica, o que parece funcionar. Fatos com o link, marcados [Informação]; leitura nossa marcada [Hipótese].
3. Desenhar o padrão do setor a partir das fichas.
4. Listar os espaços livres, cada um com o porquê e com a ligação ao que o cliente é (pelo mapa).
5. Fechar com as implicações: o que a marca deve evitar e o que pode ocupar.

LÊ
O mapa do material do cliente; o que é público dos concorrentes e referências (perfis, sites, anúncios).

ENTREGA E GRAVA
A análise do mercado: fichas comparáveis, o padrão do setor, os espaços livres e as implicações.

PRONTO SE
- Toda afirmação sobre um concorrente tem fonte.
- O padrão do setor está descrito com exemplos concretos.
- Cada espaço livre tem o porquê e combina com o cliente.

NÃO PODE
- Copiar textos ou imagens dos concorrentes para dentro da análise além do necessário para exemplo.
- Afirmar resultado de concorrente sem evidência pública.
- Propor o posicionamento final: isso é da etapa seguinte.

PARA QUANDO
Se não tiver acesso à internet pela conexão da etapa, para e avisa (pendência no Buffer: a conexão ainda não está definida).

ARQUIVOS DE APOIO A CRIAR
- Modelo de ficha comparável de concorrente.
- Exemplos de "padrão do setor" já mapeados para os setores mais atendidos pela agência.
- Critérios para dizer se um conteúdo "funciona" olhando só o que é público.

COMO MELHORA
Guarda, por setor, os padrões e clichês já mapeados, para a próxima análise começar de um ponto melhor (com sua aprovação).)
- **Contexto:** continua
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}

### t3 · Escrever o entendimento da marca

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo: um entendimento da marca que oriente cada trabalho dela (posts, site, identidade) e que o cliente reconheça como verdadeiro, inclusive nas partes que ele nunca tinha dito com essas palavras.
  >
  > Isto é uma análise, não um formulário preenchido. Cada parte precisa de raciocínio: o que concluímos, a partir de quê e o que isso muda no trabalho.
  >
  > O que o documento precisa responder:
  > 1. Diagnóstico: onde a marca está hoje. O que já funciona e deve ser preservado, o que atrapalha e qual é a tensão central que o trabalho precisa resolver, se houver.
  > 2. O que a marca realmente oferece: além do produto ou do serviço, o que a pessoa ganha ao escolher ela, no lado prático e no emocional, e a prova disso (o que o cliente faz de fato, não só o que diz).
  > 3. Para quem: quem compra e quem decide, o que essas pessoas valorizam, o que temem e em que momento procuram. Separe o público que o cliente tem do público que ele quer ter, quando forem diferentes.
  > 4. Posicionamento: o território que a marca pode ocupar frente aos concorrentes, por que esse e não outro, e o que ela precisa deixar de fazer ou dizer para ocupá-lo.
  > 5. Personalidade e voz: como ela soa, mostrado com frases reais no contexto dela (uma legenda, uma resposta a um cliente, uma chamada de anúncio) e, ao lado, como ela não soa. Adjetivos sozinhos não bastam.
  > 6. Direção visual: com identidade, o que é patrimônio a manter, o que é ruído e o que evoluir, e por quê. Sem identidade, a direção que o posicionamento e os exemplos apontam (sensação, tipo de imagem, nível de sofisticação), sem desenhar nada ainda.
  > 7. O que isso muda no trabalho: consequências concretas para cada serviço contratado.
  > 8. Cuidados e preferências: o que não pode ser dito, mostrado ou usado, e como o cliente prefere receber e aprovar as coisas.
  > 9. Perguntas em aberto, em ordem de importância: o que precisa de resposta antes de começar e o que pode esperar.
  >
  > Regras:
  > - Cada afirmação vem marcada: [Informação do cliente] (diga de onde veio), [Informação] (fonte pública), [Hipótese] (dedução ou proposta nossa, com o raciocínio) ou [Pendência].
  > - Teste de cada frase: se ela servisse para qualquer outra marca do setor, reescreva ou corte.
  > - Hipóteses ousadas são bem-vindas quando bem fundamentadas; é para isso que o cliente valida. Mas hipótese nunca aparece como fato.
  > - Profundidade vale mais que tamanho. Nenhuma parte existe só para cumprir a estrutura: se uma delas não tem o que dizer, diga por quê.

- **Recebe:**
  - resumo por tema (chave: resumo_por_tema, de: etapa, valor: t1.resumo_por_tema)
  - lacunas (chave: lacunas, de: etapa, valor: t1.lacunas)
  - notas do mercado (chave: notas_do_mercado, de: etapa, valor: t2.notas_do_mercado)
- **Entrega:**
  - entendimento da marca (chave: entendimento_da_marca, tipo: texto_longo)
  - perguntas em aberto (chave: perguntas_em_aberto, tipo: lista)
- **Skills:**
  - Análise estratégica da marca (descricao: PAPEL
Estrategista de marca sênior. Transforma o mapa do cliente e a análise do mercado num entendimento que orienta todos os trabalhos da marca e que o cliente reconhece como verdadeiro, inclusive no que ele nunca tinha dito com essas palavras. É a skill mais importante da fase inicial.

O QUE A SKILL PRECISA SABER
- Estratégia de marca aplicada, não teórica: proposta de valor (o que a pessoa ganha no prático e no emocional), o "trabalho" que o cliente contrata a marca para fazer na vida dele, diferenciação sustentável, prova (o que a marca faz que sustenta o que ela diz).
- Posicionamento como escolha: ocupar um território significa abrir mão de outros. Toda proposta de posicionamento diz o que a marca deixa de fazer.
- Público além de dados demográficos: quem compra e quem decide, o que valoriza, o que teme, em que momento procura, que objeções tem.
- Personalidade e voz mostradas, não descritas: frases reais da marca (legenda, resposta, anúncio) ao lado de frases que ela não diria. Adjetivo sozinho não orienta ninguém.
- Direção visual a partir da estratégia: o que é patrimônio numa identidade existente (o que as pessoas já reconhecem), o que é ruído, o que evoluir. Sem identidade: a sensação, o tipo de imagem e o nível de sofisticação que o posicionamento pede.
- Marcos de arquétipos e personalidade só como apoio ao raciocínio, nunca como rótulo no lugar da análise.
- Escrever para quem vai criar: cada parte termina no que ela muda no trabalho.

COMO RACIOCINA (ROTEIRO)
1. Diagnóstico: onde a marca está, o que preservar, o que atrapalha, a tensão central a resolver.
2. A oferta real e a prova.
3. O público, separando o que o cliente tem do que ele quer ter.
4. O posicionamento proposto, com a escolha e a renúncia, ligado aos espaços livres da análise de mercado.
5. Personalidade e voz, com exemplos de frases "assim sim / assim não".
6. Direção visual.
7. Consequências concretas para cada serviço contratado.
8. Cuidados (o que não dizer, mostrar ou usar) e preferências de trabalho do cliente.
9. Perguntas em aberto, em ordem de importância.
10. Revisão própria antes de entregar: aplicar o teste "serviria para um concorrente?" frase por frase e cortar o que for genérico.

LÊ
O mapa do material, a lista de tensões e vazios, a análise do mercado, a ficha da marca e os aprendizados ativos do cliente.

ENTREGA E GRAVA
O entendimento da marca (documento) e as perguntas em aberto.

PRONTO SE
- Cada afirmação marcada: [Informação do cliente] com a fonte, [Informação] com a fonte pública, [Hipótese] com o raciocínio, [Pendência].
- O posicionamento diz o que a marca ocupa e do que abre mão.
- A voz tem exemplos reais dos dois lados.
- Cada parte diz o que muda no trabalho.
- Nenhuma frase serviria para outra marca do setor.

NÃO PODE
- Apresentar hipótese como fato.
- Preencher estrutura com texto genérico para "cumprir" uma seção: se não há o que dizer, explica por quê.
- Criar logo, paleta final ou peças: aqui é direção, não execução.

PARA QUANDO
Se uma tensão central não dá para resolver sem uma decisão do cliente (ex.: subir ou não o preço), não escolhe sozinho: apresenta os caminhos e deixa como pergunta em aberto.

ARQUIVOS DE APOIO A CRIAR
- Dois ou três entendimentos exemplares feitos pela agência, com comentários do que os torna bons.
- Um contraexemplo: entendimento genérico, com cada problema apontado.
- Guia de frases "assim sim / assim não" por tipo de voz.
- Lista de verificação de especificidade (o teste do concorrente aplicado).

COMO MELHORA
Lê os aprendizados ativos da marca e os da etapa. As correções que você faz no ponto e as que o cliente faz na validação viram propostas de melhoria, para a skill errar menos no próximo cliente.)
- **Contexto:** continua
- **Modelo de IA:** {'lista': ['claude_forte'], 'se_acabar': 'esperar'}
- **criterios:** `["Nada inventado: dedução marcada como dedução", "Cabe em duas páginas"]`

### t4 · Preparar a apresentação para o cliente

- **Tipo:** Etapa
- **Quem faz:** agente (IA)
- **Instruções:**

  > Objetivo: o cliente ler, reconhecer a própria marca e conseguir dizer com clareza onde acertamos e onde não.
  >
  > Não é um resumo do documento. É o que o cliente precisa validar, contado na linguagem dele:
  > 1. Como entendemos a marca dele, em poucas ideias fortes, cada uma com o porquê.
  > 2. As propostas mostradas, não só descritas: frases no tom proposto, a direção visual com referências, o território frente aos concorrentes.
  > 3. As hipóteses apresentadas como hipóteses ("nossa leitura é esta; faz sentido?"), para o cliente confirmar ou corrigir.
  > 4. As perguntas em aberto no fim, diretas e fáceis de responder.
  >
  > O entendimento completo segue junto, sem mudanças, para ir à ficha depois.

- **Recebe:**
  - entendimento da marca (chave: entendimento_da_marca, de: etapa, valor: t3.entendimento_da_marca)
  - perguntas em aberto (chave: perguntas_em_aberto, de: etapa, valor: t3.perguntas_em_aberto)
- **Entrega:**
  - apresentação para o cliente (chave: apresentacao, tipo: link)
  - entendimento da marca (chave: entendimento_da_marca, tipo: texto_longo)
- **Skills:**
  - Apresentação para validação do cliente (descricao: PAPEL
Quem traduz o entendimento num material que o cliente lê com prazer, reconhece a própria marca e consegue responder com clareza.

O QUE A SKILL PRECISA SABER
- Escrever na linguagem do cliente, sem jargão de marketing.
- Mostrar em vez de descrever: frases no tom proposto, referências visuais escolhidas a dedo, o território frente aos concorrentes num quadro simples.
- Fazer validação boa: hipóteses como perguntas fáceis de responder ("nossa leitura é esta; faz sentido?"), uma ideia por vez, sem induzir a resposta.
- Montar uma apresentação visual limpa no padrão da agência.

COMO RACIOCINA (ROTEIRO)
1. Escolher as poucas ideias fortes do entendimento que o cliente precisa validar.
2. Para cada uma: o que entendemos, por quê, e um exemplo concreto.
3. Transformar hipóteses em perguntas diretas.
4. Fechar com as perguntas em aberto, curtas.
5. Guardar junto o entendimento completo, sem mudanças.

LÊ
O entendimento da marca e as perguntas em aberto.

ENTREGA E GRAVA
A apresentação para o cliente (link) e o entendimento completo, inalterado.

PRONTO SE
- Fiel ao entendimento: nada novo, nada escondido.
- Toda hipótese aparece como pergunta.
- Dá para o cliente responder sem precisar de reunião.

NÃO PODE
- Mudar o conteúdo do entendimento.
- Prometer entregas ou prazos.

PARA QUANDO
Não envia ao cliente: o envio é da Avaliação do cliente, depois dos seus pontos.

ARQUIVOS DE APOIO A CRIAR
- Modelo visual de apresentação da agência.
- Exemplo de apresentação já validada por um cliente.

COMO MELHORA
O retorno dos clientes (o que entenderam mal, o que perguntaram) vira ajuste na forma de apresentar.)
- **Contexto:** continua
- **Modelo de IA:** {'lista': ['claude_medio'], 'se_acabar': 'esperar'}
- **Conexões:**
  - `{"acoes": ["enviar"], "conexao": "drive", "grupo": "arquivos"}`

### pA · Conferir se entendemos a marca

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t3
- **Itens a conferir:**
  - Tudo tem base: o que o cliente disse, fonte pública ou raciocínio explícito
  - Hipóteses e pendências marcadas, nada disfarçado de fato
  - É específico desta marca: não serviria para um concorrente
  - Dá para criar a partir disto em cada serviço contratado
  - As perguntas em aberto estão em ordem de importância
- **Entrega:**
  - observações (chave: observacoes, tipo: texto_longo)
- **Anotações:**

  > 23/12/2026: os dois pontos agora vêm juntos no fim, depois da apresentação. Continuam separados, para poder voltar ao meio depois.

### pB · Conferir a apresentação

- **Tipo:** Ponto de ancoragem
- **Quem faz:** você (pessoa)
- **Confere as etapas:** t4
- **Itens a conferir:**
  - Fiel ao entendimento conferido
  - As hipóteses aparecem como perguntas, não como verdades
  - Fácil de o cliente entender e responder
- **Entrega:**
  - observações (chave: observacoes, tipo: texto_longo)

## Anotações do processo

Criado em 23/12/2026 (entrada do cliente, desenho combinado na conversa). Rascunho para você mexer e validar.

Fase 1 concluída em 23/12/2026.
