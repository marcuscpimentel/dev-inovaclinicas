# ic-processos

Cópia de segurança dos processos da agência InovaClínicas (frente 2).

A casa dos processos é o artefato "Processos da agência", no claude.ai. Este repositório guarda uma cópia, para o caso de algo dar errado. Não edite aqui: as mudanças são feitas no artefato, e uma cópia nova substitui esta.

Cópia de 28/12/2026.

## Como está organizado

| Pasta ou arquivo | O que tem |
|---|---|
| `INDICE.md` | A lista dos 61 processos por setor, com etapas, pontos e onde cada um está no caminho de revisão |
| `processos/` | Um arquivo por processo, separado por setor, para ler: dados, etapas, instruções, skills, conexões e anotações |
| `fluxos/` | Um arquivo por fluxo (5): os processos ligados e as ligações |
| `ROTINAS_E_GATILHOS.md` | As 20 rotinas e gatilhos, ligados e desligados |
| `dados/` | Os dados exatos do artefato, em JSON, para restaurar se precisar |
| `pagina/index.html` | A própria página do artefato, o desenho da ferramenta. Com ela e com `dados/` dá para refazer o artefato inteiro |
| `conferencia.sha256` | A lista de conferência: a impressão digital de cada arquivo, para conferir que nada mudou na cópia |

## Os dados (`dados/`)

| Arquivo | O que é |
|---|---|
| `processos.json` | Os 61 processos atuais, no formato do mHBOS 2.0 |
| `fluxos.json` | Os 5 fluxos |
| `rotinas_e_gatilhos.json` | As 20 rotinas e gatilhos |
| `versao1_processos.json` | Os 47 processos da versão 1, guardados intactos (cópia de 22/12/2026) |
| `buffer_e_historico.json` | O buffer antigo do artefato (37 anotações, 17 delas no histórico). O buffer passou para o repositório ic-projmanager em 28/12/2026 |
| `catalogo.json` | O catálogo geral: conexões e outros dados da ferramenta |
| `config.json` | As configurações: acontecimentos e assuntos do buffer |

Os arquivos de `processos/`, `fluxos/`, `INDICE.md` e `ROTINAS_E_GATILHOS.md` são gerados a partir de `dados/`. Se houver diferença, vale `dados/`.

O banco do artefato conta 220 documentos. A cópia tem os 173 que a página usa. Os outros 47 estão numa parte do banco que a página não lê mais, e não foram encontrados pelo nome.
