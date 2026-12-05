# Uso de IA

Ferramenta utilizada: Claude (claude.ai). [confirmar se alguém usou outra ferramenta]

# Obtenção de evidências para diagrama de atividades

O diagrama de atividades foi inicialmente desenvolvido com base em uso, e foi enviado o diagrama para IA com o seguinte prompt:

> Referente ao repositório: https://github.com/ankitects/anki
> Obtenha evidências dentro do código que corroboram com as afirmações apresentadas no diagrama enviado

# Conversão do diagrama de pacotes

O diagrama de pacotes foi feito em sketch, porém o Anki utiliza notação em Mermaid, então foi enviado o diagrama para a IA, pedindo para converter para codigo nos padrões Mermaid.

# Diagramas de contexto e classes

Esses dois diagramas foram feitos em PlantUML, a partir do que a gente já tinha levantado do código (collection.py, decks.py, cards.py, models.py). A IA ajudou a revisar os diagramas antes de ir para a documentação do trabalho.

Principais prompts (resumidos):

> Refaça esses dois diagramas (contexto e classes) com base nas revisões feitas por mim
> Faça com base nesse slide (slides da disciplina e do Sommerville)

O que foi aproveitado:
- o modelo dos diagramas, no estilo dos slides (associação com nome e multiplicidade, dependência tracejada, contexto no estilo do Sommerville)
- as correções que a revisão confirmou: path público e sched na classe Collection, new_deck no DeckManager, add_dict e update_dict no ModelManager, e o retorno OpChangesWithCount no add_note

O que foi descartado:
- os métodos get(did) do DeckManager e save(notetype) do ModelManager, que não apareceram na referência da API
- a seta "Usuário → AnkiWeb: estudar online" do contexto, por falta de fonte
- um diagrama de atividades e uma primeira versão do diagrama de pacotes que a IA sugeriu e a gente não usou

Como foi verificado:
- a página de arquitetura do Anki (docs-site/developers/architecture.mdx)
- a referência da API do Anki (dev-docs.ankiweb.net), para classes e métodos
- o arquivo qt/aqt/mediasrv.py, para a relação entre o ts, o aqt e o backend
- um da dupla conferiu os elementos que o outro desenhou

# Correção ortográfica dos textos

A IA foi usada para corrigir ortografia e pontuação dos textos do trabalho, sem mudar o conteúdo.
