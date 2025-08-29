# Trilha Java Básico - POO iPhone

## Diagrama UML

```
classDiagram
    interface IReprodutorMusical {
        +tocar()
        +pausar()
        +selecionarMusica(musica: String)
    }

    interface IAparelhoTelefonico {
        +ligar(numero: String)
        +atender()
        +iniciarCorreioVoz()
    }

    interface INavegadorInternet {
        +exibirPagina(url: String)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class iPhone {
        -musicaAtual: String
        -numeroDiscado: String
        -urlAtual: String
    }

    iPhone ..|> IReprodutorMusical
    iPhone ..|> IAparelhoTelefonico
    iPhone ..|> INavegadorInternet
