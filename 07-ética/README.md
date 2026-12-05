# 7. Ética e responsabilidade

## Questão 1: segurança e responsabilidade sobre vulnerabilidades

### O problema

O Anki guarda os estudos das pessoas (cartões, anotações, histórico) e mostra conteúdo que vem de fora: baralhos compartilhados, mídia dentro dos cartões e add-ons de terceiros. Esse conteúdo pode ser malicioso. Além disso, o programa abre um servidor local para as telas web funcionarem. Se alguma verificação falha, um baralho ou um site malicioso poderia ler arquivos do computador de quem usa o Anki. O risco é real e recai sobre o usuário, que em geral confia no baralho que baixou.

### Evidências no projeto

- **Releases com correções de segurança:** as notas da release 26.09 trazem correções importantes de segurança para baralhos compartilhados, e as da 25.09.3 corrigem o servidor local de mídia. Também existe a 25.09.4, lançada como release de segurança. Os textos estão na página Releases do repositório (https://github.com/ankitects/anki/releases).
- **O código trata o conteúdo do usuário como não confiável.** Arquivo `qt/aqt/mediasrv.py`:
  - `UNTRUSTED_MEDIA_CSP`: política de segurança aplicada à mídia da coleção, que bloqueia scripts. O comentário diz que a mídia da coleção é conteúdo não confiável e que `allow-scripts` nunca deve ser adicionado.
  - Função `handle_request`: recusa pedidos que não vêm da própria máquina (`denied non-local host` e `denied non-local origin`, com `abort(403)`).
  - Função `ensure_safe_path`: protege contra acesso a pastas fora da permitida (comentário "protect against directory traversal").
  - Função `legacy_page_data`: o comentário explica que o JavaScript do conteúdo de um campo não pode rodar no editor, porque teria acesso à API interna e isso é um risco de segurança.
  - Função `_check_dynamic_request_permissions`: exige o cabeçalho de conteúdo correto e uma chave de acesso (`_APIKEY`), e só libera um conjunto pequeno de endpoints para as telas de revisão.

### Responsabilidade do engenheiro de software

- Tratar tudo que vem de fora (arquivos, baralhos, add-ons) como não confiável, e dar a cada parte do sistema só o acesso de que ela precisa.
- Validar caminhos e origens das requisições e testar esses casos, como o código do Anki faz.
- Corrigir vulnerabilidades com rapidez, publicar a correção e avisar quem usa, como mostram as releases de segurança.
- Avisar os desenvolvedores de add-ons sobre mudanças que quebram compatibilidade, para eles poderem se adaptar.
- Se achar uma falha, comunicar ao projeto de forma responsável, sem divulgar detalhes que ajudem a explorá-la antes da correção.

## Questão 2: acessibilidade

### O problema

O Anki é uma ferramenta de estudo usada por muita gente, e quem tem deficiência visual depende de leitores de tela e de navegação pelo teclado. Se botões e campos não têm rótulo claro, a pessoa não consegue usar o programa, e o problema não é só de conforto: ela fica fora de uma ferramenta que outros estudantes usam para aprender. Funcionalidades visuais, como a oclusão de imagem, aumentam essa tensão, porque dependem de enxergar a imagem.

### Evidências no projeto

- **Issue #4661** (https://github.com/ankitects/anki/issues/4661): uma issue de acompanhamento da acessibilidade da tela principal. Ela relaciona outras issues e PRs (#4553, #4511 e #2347) e pede que alguém use um leitor de tela, procure onde trava (botões ou campos sem rótulo claro) e registre o que encontrar.
- A própria issue diz que o assunto será retomado depois da reformulação da tela principal, ou seja, a acessibilidade ainda não está resolvida.

### Responsabilidade do engenheiro de software

- Pensar na acessibilidade desde o projeto da interface: rótulos nos botões e campos, navegação por teclado e contraste.
- Testar com as ferramentas que as pessoas usam (por exemplo, um leitor de tela como o NVDA), em vez de supor que funciona.
- Ouvir quem usa as tecnologias assistivas e tratar os problemas relatados como defeitos, e não como pedidos opcionais.
- Documentar as limitações conhecidas, para ninguém descobrir só depois de começar a usar.
