# Rapigol

Fútbol de mesa con fichas: tablero de madera, dos equipos de 11 chapas numeradas (1 arquero fijo + 10 de campo), una pelota tipo botón y un tirón de paleta por turno. Primero en hacer 5 goles.

Prototipo jugable en **un solo archivo**: `index.html` (HTML + CSS + JS, sin dependencias).

## Cómo jugarlo

Abrí `index.html` en el navegador (`file://` alcanza) o levantá un servidor local:

```bash
python3 -m http.server 8899 --directory .
# http://localhost:8899/
```

## Cómo se juega

- **Tiro:** arrastrá una ficha hacia atrás como con una paleta y soltá; la potencia sale de la distancia del tirón. También está el control opcional de 3 clics: ficha → dirección → potencia.
- **Posesión:** es del último que tocó la pelota. Si la tocás y el rival no la toca después, seguís jugando; si en tu turno no la tocás, pasa el rival.
- **Offside:** si tirás y la pelota toca después a un compañero que estaba en posición adelantada —en la mitad rival, más cerca de su arco que la pelota en el momento del tiro —un pase atrás nunca es offside— y con a lo sumo un rival entre él y la línea de fondo, como en el fútbol: si hay dos o más rivales, está habilitado—, perdés la posesión y saca el rival; en su propio campo nunca hay offside. Al armarte el tiro, los aros ámbar señalan a los compañeros que están adelantados (si la pelota los toca, offside). Se mide al pegarle: el que tira no cuenta. Se cobra en el instante del toque: aunque la pelota después entrara al arco o saliera afuera, vale el offside. Al saque inicial nadie está adelantado.
- **Afuera:** con las paredes apagadas (opcional), si te pasás de potencia la pelota se va afuera y saca el rival.
- **Energía:** cada ficha tiene su barra; cuanto más la usás, menos potencia y menos recorrido (agotada, con la barra roja, conserva sólo el 12 %: apenas se mueve). El arquero no se cansa. Se descansa un poco al cambiar el turno y entero con cada suplente.
- **Choques:** la pelota golpea a las fichas pero casi no las corre (una ficha pesada aguanta el impacto y se mueve unos pocos centímetros); al revés, la ficha le pega a la pelota con fuerza ×1,88.
- **Azar por potencia:** con poca potencia el tiro sale derecho; con potencia alta la dirección se sortea en un cono que crece con el cuadrado de la potencia (hasta ±5,7° al tope). El desvío ya sale sorteado, así que la repetición lo reproduce igual.
- **Cancha:** tablero de 1344×784 con líneas escaladas 1,4× respecto del primer prototipo.
- **Suplentes:** 4 por equipo (12–15). En tu turno tocá un chip del banco y después el titular que sale; el que entra viene fresco.
- **Formaciones:** 5 clásicas por equipo (4-3-3, 4-4-2, 3-5-2, 4-2-3-1, 5-3-2) al iniciar el partido.
- **Modos:** 1 jugador vs CPU, 2 jugadores, o CPU contra CPU (revancha automática a los 4 s).
- **Opciones persistentes:** modo, sonido, paredes, control de 3 clics y formaciones quedan guardadas en `localStorage`.

## Repetición

Cada partida terminada (o a medias) se graba en el cliente como la lista de jugadas: cada tiro con ficha, dirección, potencia y paredes, más los cambios de suplentes. Como la física es determinista, rehacer esas jugadas reproduce la partida idéntica, así que:

- **🎬 Repetición (n)** abre el reproductor: `⏮ ⏪ ▶/⏸ ⏩ ⏭`, barra de tiempo, selector de partida y velocidad ×0,25 a ×4.
- Teclado: espacio = play/pausa, ← → = jugada anterior/siguiente.
- Se guardan hasta 30 partidas en `localStorage` (`rapigol.matches.v2`).
- Los tiros de la IA llevan ruido deliberado (`Math.random`) y los tiros fuertes llevan el desvío por potencia; ambos quedan grabados ya sorteados (la dirección guardada es la que salió), por eso la repetición no depende del azar.

La clave de `localStorage` lleva versión: al cambiar la física se subió a `v2` y las partidas guardadas con una versión anterior se descartan solas.

## Licencia

MIT
