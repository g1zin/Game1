# Game1 · Java 2D

Early Java AWT game study · A game loop, sprite rendering, keyboard movement and a health HUD.

## Português

Meu primeiro projeto em Java. Comece pelo [loop principal](src/com/gibirus/main/Game.java) e siga a entrada do teclado até o [jogador](src/com/gibirus/entities/Player.java). WASD e as setas controlam o movimento. A [interface](src/com/gibiris/graficos/UI.java) apresenta o estado do personagem.

O código atual espera level1.png e level2.png na pasta res. Esses mapas estão ausentes. O histórico contém uma [versão anterior com map.png](https://github.com/g1zin/Game1/tree/8ead3c2c09f9a37c43f66bd45a61934b2497faa6).

## English

My first Java project. The [world loader](src/com/gibirus/world/World.java) reads pixel data from a level image. See how the main loop updates entities and renders sprites on an AWT canvas. Import as an existing Eclipse project with Java 8 and keep src and res on the classpath. The current revision lacks both level images, so startup is incomplete.

Contributions welcome via pull requests · Guilherme Alves and [contributors](https://github.com/g1zin/Game1/graphs/contributors).

---

[Guilherme Alves](https://github.com/g1zin/g1zin) · [Portfolio](https://geum-studio.pages.dev/) · [itch.io](https://g1zinho.itch.io/)
