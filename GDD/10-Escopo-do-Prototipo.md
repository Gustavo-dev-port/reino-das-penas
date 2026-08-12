# Escopo do Protótipo

## Loop de uma partida
Partidas iniciais devem durar entre **15 e 25 minutos**.

```
Preparo (recursos, construção)
   -> Defesa (onda de inimigos)
      -> Recompensas (loot, melhorias)
         (repete até a última onda)
         -> Confronto final -> Vitória
```

## Escopo travado (primeiro protótipo jogável)
- Mapa: um lixão urbano, com carros abandonados e destroços como cobertura natural para a base
- Base de pombos
- Dois recursos (Comida, Sucata)
- Um construtor
- Uma unidade militar
- Duas torres
- Ratos como inimigos básicos (enxame)
- Rato Rei do Lixão como chefe
- Cinco ondas
- Vitória, derrota e reinício
- Interface funcional (mesmo que simples)

## Fora do escopo (protótipo)
Multiplayer, mundo aberto, campanha longa, diplomacia complexa, várias facções jogáveis, dezenas de unidades, sistema elaborado de equipamentos, cinemáticas extensas, editor de mapas público.

## Próximo passo imediato
Meta das próximas duas semanas: produzir uma cena em que um pombo possa ser selecionado e um rato percorra uma rota até o ninho. Esse teste pequeno valida a base técnica antes de investir tempo em conteúdo.

## Roadmap detalhado (10 semanas)

### Semanas 1–2 — pré-produção
- **Gustavo:** fecha o escopo, desenha o mapa do lixão, define unidades e regras, pesquisa asset packs
- **Guilherme:** configura o projeto na engine, implementa câmera, seleção e movimentação
- **Lucca:** apoia a configuração inicial, estrutura o sistema de UI/input, testa integração dos primeiros assets externos
- **Meta:** unidade controlável em um cenário de teste, já com placeholders visuais dos asset packs

### Semanas 3–4 — estrutura do Tower Defense
- **Guilherme:** rotas dos ratos (inclusive escavação), spawner de ondas, IA básica do enxame
- **Lucca:** construção de torres, ataque e vida, condições de vitória/derrota
- **Gustavo:** testa e ajusta balanceamento
- **Meta:** primeira partida completa contra os ratos, usando arte provisória

### Semanas 5–6 — economia e RTS
- Coleta de recursos (Comida, Sucata), construção da base, recrutamento, reparos, melhorias básicas
- **Meta:** economia e combate funcionando juntos

### Semanas 7–8 — identidade do jogo
- Aplicação/refino da arte (asset packs ou 4º integrante, se confirmado), sons e efeitos, interface, chefe Rato Rei, ambientação de lixão, tutorial curto
- **Meta:** versão apresentável

### Semanas 9–10 — testes e polimento
- Balanceamento, correção de bugs, performance, testes com pessoas externas, preparação da demo
- **Meta:** protótipo estável para distribuição
