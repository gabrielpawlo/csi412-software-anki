# csi412-software-anki

Trabalho prático "Software archaeology" da disciplina CSI412 – Engenharia de Software I (UFOP, semestre 2026/2, Prof. Igor Muzetti Pereira).

## Integrantes

- Gabriel Guimarães Pawlowski.
- Carlos Eduardo Barçante Gomes.

## Software analisado

Anki, um programa livre de cartões de memorização (flashcards) que usa repetição espaçada. A análise considera a release 26.09.3 (tag `26.09.3`, commit `29bb700`).

## Link para o projeto original

https://github.com/ankitects/anki

## Objetivo do trabalho

Investigar e compreender o Anki a partir de evidências reais do projeto (código-fonte, documentação, issues, pull requests, commits e releases), reconstruir parte dos seus requisitos e propor uma pequena evolução, de modo a justificar tecnicamente uma mudança no sistema.

## Resumo da proposta de evolução

**Problema:** a página de arquitetura do Anki se apresenta como "Very brief notes for now" e explica as camadas do sistema só em texto. Pacotes e dependências ficam implícitos no código, o que dificulta a entrada de novos desenvolvedores.

**Solução proposta:** adicionar à documentação um diagrama de pacotes UML, em Mermaid, mostrando as pastas principais (`qt`, `ts`, `pylib`, `rslib` e `proto`) e como elas dependem umas das outras.

**O que foi feito:** o diagrama foi traduzido para inglês, convertido para Mermaid e acrescentado em uma nova seção "Package Diagram", em `docs-site/developers/architecture.mdx`. A proposta foi registrada na issue [#6060](https://github.com/ankitects/anki/issues/6060) do Anki.

- Fork: https://github.com/barcanteCarlos/anki (branch `docs-package-diagram`)
- Pull request: [https://github.com/ankitects/anki/pull/6070]

## Como ver a intervenção

Não há código para executar, porque a mudança é de documentação.

1. Abra o fork e escolha a branch `docs-package-diagram`.
2. Abra o arquivo `docs-site/developers/architecture.mdx` e procure a seção "Package Diagram". O diagrama está dentro de um bloco `mermaid`.

Ou abra o PR [#6070](https://github.com/ankitects/anki/pull/6070)
