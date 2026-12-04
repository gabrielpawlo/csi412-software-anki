# Implementação

Link para o repositório: https://github.com/barcanteCarlos/anki

## Alterações feitas

- Convertemos o diagrama para Mermaid.
- Foi adicionada uma seção de Package Diagram em `anki/docs-site/developers/architecture.mdx` contendo o diagrama.

## Diagrama:

```mermaid
flowchart TB
    subgraph Frontend["Frontend Layer"]
        direction LR
        subgraph Desktop["Desktop Interface"]
            QT["./qt"]
        end
        subgraph Web["Web"]
            TS["./ts"]
        end
    end

    subgraph API["API Layer"]
        direction TB
        subgraph APIPublica["Public API"]
            PYLIB["./pylib/anki"]
        end
        subgraph Ponte["Python-Rust Bridge"]
            RSBRIDGE["./pylib/rsbridge"]
        end
    end

    subgraph Backend["Backend Layer"]
        subgraph Logica["Business Logic"]
            RSLIB["./rslib"]
        end
    end

    subgraph Contratos["Contracts Layer"]
        subgraph Mensagens["Message Definitions"]
            PROTO["./proto/anki"]
        end
    end

    QT -.->|uses| PYLIB
    TS -.->|uses| PYLIB
    TS -.->|uses types| PROTO
    PYLIB -.->|delegates calls| RSBRIDGE
    PYLIB -.->|uses types| PROTO
    RSBRIDGE -.->|calls native code| RSLIB
    RSLIB -.->|uses types| PROTO
```