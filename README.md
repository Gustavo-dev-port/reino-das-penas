# Reino das Penas 🕊️

RTS/Tower Defense híbrido ambientado num mundo pós-apocalíptico onde a radiação de uma matriz energética humana acelerou a evolução de várias espécies. Um bando de pombos ocupa um lixão urbano abandonado e ergue sua "Pombópolis" com sucata humana, defendendo o território contra ondas de inimigos — a começar pelos ratos, liderados pelo Rato Rei do Lixão.

## Stack
- **Engine:** Unity (C#)
- **Versão do Unity:** 🔲 a definir
- **Estilo visual:** 2D/isométrico

## Equipe

| Nome | Papel | Responsabilidades |
|---|---|---|
| Gustavo | Game Designer & Produtor | GDD, balanceamento, coordenação, curadoria visual |
| Guilherme | Lead Programmer | Sistemas core, IA, pathfinding, performance |
| Lucca | Tools & Gameplay Programming | Lógica de UI, mecânicas de torres, integração de assets |

## Documentação
Todo o Game Design Document está na pasta [`/GDD`](./GDD/00-Indice.md), dividido em páginas temáticas.

## Fluxo de trabalho
- **Quadro de tarefas:** Trello ou Notion (dia a dia da equipe)
- **Comunicação:** Discord
- **Código:** este repositório — considerar Git LFS para assets grandes (sprites, áudio)

Veja [`/docs/fluxo-de-trabalho-github.md`](./docs/fluxo-de-trabalho-github.md) para labels, templates de issue e como o GitHub se encaixa no fluxo.

## Como rodar
1. Clone o repositório
2. Abra a pasta pelo Unity Hub (versão 🔲 a definir)
3. Abra a cena inicial em `Assets/Scenes/` (🔲 a definir qual)

## Estrutura de pastas
```
Assets/
  Scripts/
    Core/          # Guilherme — sistemas centrais
    AI/             # Guilherme — IA das facções
    Pathfinding/    # Guilherme
    Economy/        # lógica de Comida/Sucata
    Towers/         # Lucca — mecânicas de torres
    Units/          # unidades RTS
    UI/             # Lucca — lógica de interface
  Art/
  Audio/
  Prefabs/
  Scenes/
  Resources/
GDD/                # Game Design Document (markdown)
docs/                # documentação de processo/fluxo de trabalho
.github/             # templates de issue e PR
```

## Licença
🔲 a definir
