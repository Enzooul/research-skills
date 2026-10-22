# Research Skills

Repositório-oficina para **pesquisa** com o Claude Code. Abra uma sessão (claude.ai/code ou local) com este repositório selecionado e o Claude descobre automaticamente as skills em `.claude/skills/`.

Curadoria de [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (licença MIT, ver `LICENSE-claude-skills`), copiada do commit `27cfcd0`.

## O que tem aqui (7 skills)

| Skill | Para que serve |
|---|---|
| `research` | Porta de entrada: classifica a pergunta e manda para a skill de pesquisa certa (ou faz uma pesquisa própria com citações). Comece por ela quando não souber qual usar. |
| `pulse` | "Termômetro" de um assunto agora: o que estão dizendo no Reddit, Hacker News, web aberta e (opcionalmente) X/Twitter num período recente. |
| `deep-research` | Pesquisa pesada para decisões importantes: transforma a pergunta em hipóteses testáveis, busca em várias fontes, cruza e verifica antes de concluir. |
| `dossier` | Dossiê de uma empresa, pessoa ou organização (due diligence, checagem de antecedentes, preparação para concorrente), com veredito e citações. |
| `deepread` | Leitura profunda de livro, artigo, PDF ou conjunto de documentos que você fornece: extrai afirmações e evidências, monta mapa do conhecimento, modo Feynman. |
| `litreview` | Revisão de literatura acadêmica via PubMed e OpenAlex (gratuitos, sem chave). |
| `patent` | Pesquisa de patentes: anterioridade, novidade, liberdade de operação e panorama de um tema. |

Ficaram de fora do catálogo de pesquisa: `grants` (financiamento do NIH, EUA), `syllabus` (leituras de disciplina) e `notebooklm` (automação de navegador no Google NotebookLM).

## Como atualizar

Copie de novo as pastas `research/<nome>/skills/<nome>` (e `research/deepread`) do repositório de origem para `.claude/skills/`.

Só as skills foram copiadas; agentes e slash commands dos plugins originais não fazem parte deste repositório, e algumas skills citam skills "irmãs" que não estão aqui — isso não impede o funcionamento.
