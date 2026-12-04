# 5. UML e compreensão do sistema

## Como os diagramas foram usados

Os diagramas seguem a ideia de UML como esboço (sketch), vista na disciplina: uma notação leve para conversar sobre uma parte do código e documentá-la, sem o objetivo de modelar o sistema inteiro. Como o Anki já existe, o uso aqui é o de engenharia reversa: os modelos explicam um código que já está pronto. Por isso,os diagrama cobre só uma parte do sistema, e cada elemento foi ligado a um arquivo ou a uma evidência do projeto.

## 1. Diagrama de contexto

![Diagrama de contexto](1%20-%20Diagrama%20de%20Contexto.png)

O diagrama mostra o Anki Desktop como uma caixa única, no centro, e os sistemas externos com que ele se relaciona, sem detalhar o que acontece dentro dele. Segue o estilo do modelo de contexto visto no material de Sommerville: o sistema no centro, cercado de outros sistemas, ligados por linhas simples.

Os sistemas externos são:
- **AnkiWeb**, o serviço de sincronização, e os **outros dispositivos** (AnkiMobile e AnkiDroid), que recebem a coleção por ele. Esses aplicativos são projetos separados e ficam fora do repositório analisado.
- **Servidor de sincronização próprio** (syncserver), alternativa ao AnkiWeb para quem hospeda a própria sincronização.
- **Sistema operacional**, que guarda os arquivos da coleção e fornece a voz sintetizada.
- **mpv**, que reproduz áudio.
- **Add-ons de terceiros**, que dependem da API do programa.

## 2. Diagrama de classes

![Diagrama de classes](2%20-%20Diagrama%20de%20Classes.png)

O diagrama mostra parte da biblioteca Python do Anki (`pylib/anki/`): as classes usadas para trabalhar com notas e cartões.

- **Collection** é o ponto de entrada: abre a coleção e oferece operações como obter cartão e nota (`get_card`, `get_note`), criar nota (`new_note`), adicionar nota a um baralho (`add_note`) e atualizar cartão e nota (`update_card`, `update_note`). Ela guarda o caminho da coleção (`path`), o agendador (`sched`) e dois gerenciadores, o de baralhos (`decks`) e o de tipos de nota (`models`). Por isso o diagrama traz associações com **DeckManager** e **ModelManager**.
- **DeckManager** cuida dos baralhos: criar um baralho novo (`new_deck`), adicionar (`add_deck`), remover (`remove`), renomear (`rename`) e listar (`all`).
- **ModelManager** cuida dos tipos de nota, que definem os campos e os modelos de cartão: listar (`all`), obter (`get`), criar (`new`), adicionar (`add_dict`) e atualizar (`update_dict`).
- **Note** representa uma nota (identificador, tipo, campos e tags). **Card** representa um cartão de estudo e guarda a nota de origem (`nid`), o baralho (`did`), o tipo, a fila e as operações de mostrar pergunta e resposta.
- Uma nota gera um ou mais cartões, daí a multiplicidade 1 para 1..* entre **Note** e **Card**.
- As setas tracejadas são dependências: a coleção e os gerenciadores usam notas e cartões, mas não os guardam como objetos. Notas e cartões ficam no banco de dados, acessados pelo backend em Rust (`_backend`).

O diagrama representa só o lado Python da biblioteca. O núcleo em Rust (`rslib/`) não está modelado.

## 3. Diagrama de pacotes

![Diagrama de pacotes](3%20-%20Diagrama%20de%20Pacotes.png)

O diagrama mostra a arquitetura em camadas do Anki, organizada por diretórios do repositório: frontend (`qt/` e `ts/`), API (`pylib/anki` e `pylib/rsbridge`), backend (`rslib/`) e contratos (`proto/anki/`).

- **Interface Desktop (`./qt`):** É a parte Qt da interface, escrita com PyQt, em `qt/aqt/`.
- **Web (`./ts`):** O código web fica dividido entre `qt/aqt/data/web/` e `ts/`, com a maior parte do código novo em `ts/`, copiada para o primeiro diretório na compilação.
- **API Pública (`./pylib/anki`):** A biblioteca Python exporta os métodos de backend, é usada pela GUI e pode ser usada em programas de linha de comando sem GUI.
- **Ponte Python-Rust (`./pylib/rsbridge`):** É um módulo Python privado dentro do `pylib/` que envolve o código Rust e o torna acessível em Python.
- **Lógica de Negócios (`./rslib`):** A maior parte da lógica de backend está nessa biblioteca Rust, e as chamadas do `pylib/` são repassadas a ela.
- **Definições de Mensagens (`./proto/anki`):** O Anki usa para definir os métodos de backend e o formato de armazenamento de alguns itens da coleção, com as definições em `proto/anki/`.

## 4. Diagrama de atividades

![Diagrama de atividades](4%20-%20Diagrama%20de%20Atividades.png)

O diagrama mostra o ciclo de revisão do Anki: o fluxo que vai da escolha de um baralho até o fim da sessão, com as etapas que se repetem a cada cartão.Ele cobre o lado Python/Qt (`qt/aqt/reviewer.py`) e o núcleo em Rust (`rslib/src/scheduler/`).

- **Decisão "Existe cartão disponível?":** O scheduler executa get_queued_cards, que devolve zero ou mais cartões pendentes e os contadores restantes.
- **Carregamento do cartão:** O `Reviewer` busca o próximo cartão no método `nextCard`. 
- **Estado do cartão:** O `Reviewer` alterna entre `_showQuestion` e `_showAnswer`.
- **Avaliação:** Os quatro botões correspondem a `answerCard(card, ease)` com `ease` restrito a 1, 2, 3 ou 4.
- **Processamento do cartão:** `build_answer` monta o `CardAnswer` a partir do cartão, dos estados e da avaliação. `answer_card` atualiza o cartão para o estado escolhido e o remove da fila.
- **Registro no revlog:** `apply_review_state` termina criando um `RevlogEntryPartial`, que alimenta o histórico de revisões.
- **Loop:** nextCard é usado depois de cada resposta.

## 5. Diagrama de sequência

![Diagrama de sequência](5%20-%20Diagrama%20de%20Sequencia.png)

O diagrama mostra o que acontece quando o usuário (o autor dos cartões) adiciona uma nota a um baralho.

1. O usuário clica em **Adicionar** na tela de adicionar notas (`aqt`).
2. A tela pede uma nota nova à coleção, do tipo escolhido (`new_note`). A coleção cria uma nota vazia e a devolve.
3. O usuário preenche os campos e as tags, e a tela guarda o que foi digitado na nota.
4. O usuário confirma, e a tela pede à coleção para adicionar a nota ao baralho (`add_note`).
5. A coleção repassa o pedido ao backend (`_backend`), que envia a nota, em Protobuf, ao `rslib`, o núcleo em Rust. O `rslib` grava a nota e seus cartões no banco de dados.
6. O resultado volta pelo mesmo caminho, até a tela, como o resultado da operação (`OpChangesWithCount`).

É uma versão simplificada: na interface real, parte dessas chamadas roda em segundo plano, por operações da própria interface (`aqt.operations`).

## Correspondências com o código

Cada elemento dos diagramas foi ligado a um lugar do projeto. Os arquivos estão na pasta `pylib/anki/`, salvo indicação.

1. **Classe Collection** (diagramas 2 e 5): `pylib/anki/collection.py`. Contém `get_card`, `get_note`, `new_note`, `add_note`, `update_card` e `update_note`, e os atributos `path`, `decks`, `models` e `sched`.
2. **Classe DeckManager** (diagrama 2): `pylib/anki/decks.py`. Contém `new_deck`, `add_deck`, `remove`, `rename` e `all`.
3. **Classe ModelManager** (diagrama 2): `pylib/anki/models.py`. Contém `all`, `new`, `add_dict` e `update_dict`.
4. **Classe Card** (diagrama 2): `pylib/anki/cards.py`. Contém `id`, `nid`, `did`, `type`, `queue`, `load()`, `question()`, `answer()` e `note()`.
5. **Classe Note** (diagramas 2 e 5): `pylib/anki/notes.py`. [Conferir os atributos no arquivo antes de entregar.]
6. **`_backend` (RustBackend)** (diagrama 5): atributo privado da coleção, usado, por exemplo, em `decks.py` na chamada `self.col._backend.add_deck(...)`. Ele leva ao módulo `pylib/rsbridge/`, que liga o Python ao Rust.
7. **Núcleo em Rust, `rslib`** (diagrama 5): pasta `rslib/`, onde fica a maior parte da lógica do backend, segundo a página de arquitetura (`docs-site/developers/architecture.mdx`).
8. **Servidor de sincronização próprio** (diagrama 1): PRs #5021 e #5036 (Dockerfile do syncserver) e, em `collection.py`, a função `sync_login`, que aceita um endereço de servidor (`endpoint`) opcional.
9. **Add-ons de terceiros** (diagrama 1): nota de compatibilidade da release 26.09b1, sobre a remoção dos módulos `anki.importing` e `anki.exporting`.
10. **mpv** (diagrama 1): PR #4913, que atualiza o mpv usado para tocar áudio.
