# Evolução Proposta

## Problema

Atualmente, o Anki não possui uma representação visual da estrutura do sistema. A organização dos pacotes e as dependências entre eles estão implícitas apenas no código-fonte. Isso torna difícil para novos desenvolvedores entenderem a arquitetura geral.

## Usuários afetados

**Novos desenvolvedores:** com um mapa visual fica mais fácil para novos desenvolvedores se orientarem quanto a estrutura do sistema.  
**Equipe de manutenção:** o diagrama é uma maneira rápida do time de manutenção identificar onde uma mudança pode impactar outros pacotes.

## Evidências

Usuário postou no fórum do Anki relatando dificuldades sobre o tamanho do código e não sabia por onde começar:


>"...i know that reading the source code is the best thing to do. But, the source code is soooo large, and i have no idea where to start (ie which file to start reading)..."


Link da publicação: https://forums.ankiweb.net/t/addon-development-for-newbies/30671

## Solução proposta

Adicionar um Diagrama de Pacotes UML ao repositório, preferencialmente em formato texto Mermaid, que é o padrão utilizado pelo Anki.

## Benefício esperado

- Novos membros entendem a estrutura do sistema em minutos.
- Melhora na comunicação da equipe, já que a equipe pode discutir arquitetura com base em uma representação comum.
- Por estar no repositório e em formato editável, facilita a evolução do diagrama junto ao código.

## Prioridade

Por ser apenas uma alteração de documentação, pode ser classificada como prioridade baixa (P3).