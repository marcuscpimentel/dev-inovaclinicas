# dev-inovaclinicas

Cópia de segurança dos processos da agência InovaClínicas (frente 2, "Dev InovaClínicas").

A casa dos processos é o artefato "Processos da agência", no claude.ai. Este repositório guarda uma cópia, para o caso de algo dar errado. Não edite aqui: as mudanças são feitas no artefato, e uma cópia nova substitui esta.

Cópia de 30/12/2026. Ela traz a estrutura do mHBOS 2.2 (blocos com regras, receitas e as memórias) e as mudanças aprovadas em 30/12/2026 nos processos trabalhados desde 28/12. O histórico das cópias anteriores fica no próprio Git (a de 28/12/2026 está na tag `copia-2026-12-28`).

## Como está organizado

| Pasta ou arquivo | O que tem |
|---|---|
| `INDICE.md` | A lista dos 70 processos por setor, com etapas, pontos e tags; e os links dos blocos e das receitas |
| `processos/` | Um arquivo por processo, separado por setor, para ler: dados, tags, memória que usa, blocos em que entra, etapas, instruções, skills, conexões e anotações |
| `blocos/` | Um arquivo por bloco (21): as regras (precisa de, começa quando, ao terminar grava, tempo estimado), os processos ligados e as ligações. Os blocos eram os antigos fluxos |
| `receitas/` | Um arquivo por receita (6): os blocos de cada serviço, cada um "uma vez" ou "por período" |
| `MEMORIAS_E_TAGS.md` | As partes da memória (context) com o processo dono de cada uma, as tags, os campos novos do cadastro e os setores |
| `ROTINAS_E_GATILHOS.md` | As 18 rotinas e gatilhos, ligados e desligados |
| `dados/` | Os dados exatos do artefato, em JSON, para restaurar se precisar |
| `pagina/index.html` | A própria página do artefato, o desenho da ferramenta. Com ela e com `dados/` dá para refazer o artefato inteiro |
| `conferencia.sha256` | A lista de conferência: a impressão digital de cada arquivo, para conferir que nada mudou na cópia |

## Os dados (`dados/`)

| Arquivo | O que é |
|---|---|
| `processos.json` | Os 70 processos atuais, no formato do mHBOS 2.0 com os campos da 2.2 (memória, quem faz vem do cliente, tags) |
| `blocos.json` | Os 21 blocos, com as regras no formato do mHBOS 2.2. No banco do artefato a coleção ainda se chama `fluxos` |
| `receitas.json` | As 6 receitas |
| `rotinas_e_gatilhos.json` | As 18 rotinas e gatilhos |
| `versao1_processos.json` | Os 47 processos da versão 1, guardados intactos (cópia de 22/12/2026) |
| `buffer_e_historico.json` | O buffer antigo do artefato (37 anotações). O buffer passou para o repositório ic-projmanager em 28/12/2026 |
| `catalogo.json` | O catálogo geral: conexões, setores, tags, memórias e campos novos do cadastro |
| `config.json` | As configurações: acontecimentos e assuntos do buffer |

Os arquivos de `processos/`, `blocos/`, `receitas/`, `INDICE.md`, `MEMORIAS_E_TAGS.md` e `ROTINAS_E_GATILHOS.md` são gerados a partir de `dados/`. Se houver diferença, vale `dados/`.

O banco do artefato conta 249 documentos. A cópia tem os 202 que a página usa. Os outros 47 estão numa parte do banco que a página não lê mais, como já estava na cópia de 28/12/2026.

## O que mudou desde a cópia de 28/12/2026

- A pasta `fluxos/` virou `blocos/`, com as regras de cada bloco (21 blocos; eram 5 fluxos).
- Pasta nova `receitas/` e arquivo novo `MEMORIAS_E_TAGS.md`.
- Setor novo "Acervo", com 7 processos.
- Saíram 4 processos: Preparar pastas e acessos internos, Registrar a estratégia na ficha da marca, Alteração da estratégia e Posts da agência em formatos fixos.
- O campo "Revisão" dos processos saiu; no lugar dele, a tag "Fase 1 concluída", com a data da entrevista nas anotações.
- Rotinas: saíram au_15 e au_19; au_16 está desligada; au_17 aplica a receita "Contrato"; au_20 mudou.
- O repositório se chamava `ic-processos` e passou a se chamar `dev-inovaclinicas`.

Sem dados pessoais de clientes: só a parte processual.
