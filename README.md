# BsideDrop

Dashboard web dinâmico construído a partir da refatoração de um layout clássico de barra lateral (*sidebar*) de 2020, integrado em tempo real à API pública **wttr.in** para consulta de condições meteorológicas em português (`pt-BR`).

![Preview do BsideDrop](./img.png)

## Funcionalidades

- **Consulta climática em tempo real:** consumo da API `wttr.in` utilizando `fetch()` nativo para exibir temperatura atual, umidade, velocidade do vento e condição climática local.
- **Interface com navegação lateral:** layout responsivo organizado em menu lateral (*sidebar*) e área principal de visualização em cards.
- **Refatoração front-end:** modernização de estrutura HTML/CSS estática para uma interface dinâmica orientada a dados externos sem dependência de frameworks.

## Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla + Fetch API)**
- **wttr.in API** (dados meteorológicos em JSON/texto)

## Estrutura do Projeto

```text
bsidedrop/
├── index.html   # Estrutura do dashboard e menu lateral
├── style.css    # Estilização da sidebar, grid e cards climáticos
├── script.js    # Requisições assíncronas à API wttr.in e atualização do DOM
├── img.png      # Captura de tela da interface em funcionamento
└── README.md    # Documentação do projeto
