# Reino das Penas 🕊️

Protótipo de RTS/Tower Defense híbrido ambientado em um mundo paralelo onde os animais evoluíram inteligência de nível humano. Um reino medieval de pombos antropomórficos precisa se defender de facções de gatos e cães (águias entram em uma fase futura), misturando estratégia séria com humor.

## Stack
- **Engine:** Unity
- **Versão do Unity:** 🔲 a definir
- **Linguagem:** C#

## Equipe

| Nome | Papel | Responsabilidades |
|---|---|---|
| Gustavo | Game Designer & Produtor | GDD, balanceamento, coordenação, curadoria visual |
| Guilherme | Lead Programmer | Sistemas core, IA, pathfinding, performance |
| Lucca | Tools & Gameplay Programming | Lógica de UI, mecânicas de torres, integração de assets |

## Documentação
Todo o Game Design Document está na pasta [`/GDD`](./GDD/00-Indice.md), dividido em páginas temáticas.

## Fluxo de trabalho
Board kanban semanal — veja [`/docs/fluxo-de-trabalho-github.md`](./docs/fluxo-de-trabalho-github.md) para como configurar o GitHub Projects, labels e templates de issue.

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
