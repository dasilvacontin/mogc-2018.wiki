# Lista de juegos

## Naves (?), by [@lenaff8](https://twitter.com/lenaff8)

![screenshot o gif](https://github.com/lenaff8/Node/blob/master/Gaem/naves.gif)

[Heroku Link](http://gaemnaves.herokuapp.com/) • [GitHub Repo](https://github.com/lenaff8/Node/tree/master/Gaem)

Descripción: Bullet Hell PvE y PvP.

Controles:
- WASD: Movimiento
- L Click: Disparo

Algoritmo: El cliente envía los inputs al servidor, éste calcula la siguiente posición y la envía de nuevo a los clientes para renderizar los objetos en las nuevas posiciones. WIP: Client-side prediction and Server Reconciliation.

## Fatheroes, by [@aslogd](https://twitter.com/aslogd)

![screenshot o gif](https://raw.githubusercontent.com/AsLogd/multiplayer/master/fatheroes.png)

[Heroku Link](https://fatheroes.herokuapp.com/) • [GitHub Repo](https://github.com/aslogd/multiplayer)

Descripción: Juego lucha tipo brawler

Controles:
- W: saltar
- A/D: Mover izquierda derecha
- S: Descenso rápido 

Algoritmo: Server-side authority. Los clientes envían inputs al servidor, y éste se encarga de simular el juego y enviar los estados confirmados

## Multi-server map, by [@ofpau](https://github.com/ofpau)

[GitHub Repo](https://github.com/ofpau/mog-map/)

Descripción: Mapa de un mundo con diferentes servers por zonas o sectores geográficos.

Controles:
- W/A/S/D: Mover Up, Left, Down, Right


## Juego 2

etc

### Plantilla de ejemplo:

## ag-drift, by [@dasilvacontin](https://twitter.com/dasilvacontin)

![screenshot o gif](https://camo.githubusercontent.com/2e7ef5c9bb4308ca8f95d548bd97f289e03df864/68747470733a2f2f6d656469612e67697068792e636f6d2f6d656469612f753268305a33534b5831364e792f67697068792e676966)

[Heroku Link](https://ag-drift.herokuapp.com/) • [GitHub Repo](https://github.com/dasilvacontin/ag-drift)

Descripción: Juego de carreras de naves anti-gravedad.

Controles:
- Up Arrow: Acelerar
- Left/Right Arrow: Girar 90 grados
- A/D: Side boosters
- S: boost 

Algoritmo: simulation determinista sincronizada mediante broadcast de eventos. Con rollback/re-simulación tanto en el cliente como en el servidor.


