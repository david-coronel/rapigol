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
- **Afuera:** con las paredes apagadas (opcional), si te pasás de potencia la pelota se va afuera y saca el rival.
- **Energía:** cada ficha tiene su barra; cuanto más la usás, menos potencia (con la barra roja pega la mitad). El arquero no se cansa.
- **Suplentes:** 4 por equipo (12–15). En tu turno tocá un chip del banco y después el titular que sale; el que entra viene fresco.
- **Formaciones:** 5 clásicas por equipo (4-3-3, 4-4-2, 3-5-2, 4-2-3-1, 5-3-2) al iniciar el partido.
- **Modos:** 1 jugador vs CPU, 2 jugadores, o CPU contra CPU (revancha automática a los 4 s).
- **Opciones persistentes:** modo, sonido, paredes, control de 3 clics y formaciones quedan guardadas en `localStorage`.

## Repetición

Cada partida terminada (o a medias) se graba en el cliente como la lista de jugadas: cada tiro con ficha, dirección, potencia y paredes, más los cambios de suplentes. Como la física es determinista, rehacer esas jugadas reproduce la partida idéntica, así que:

- **🎬 Repetición (n)** abre el reproductor: `⏮ ⏪ ▶/⏸ ⏩ ⏭`, barra de tiempo, selector de partida y velocidad ×0,25 a ×4.
- Teclado: espacio = play/pausa, ← → = jugada anterior/siguiente.
- Se guardan hasta 30 partidas en `localStorage` (`rapigol.matches.v1`).
- Los tiros de la IA llevan ruido deliberado (`Math.random`); quedan grabados tal como salieron, por eso la repetición no depende del azar.

Si se cambia la física, las partidas guardadas con una versión anterior pueden dejar de reproducirse exactamente igual (el formato no lleva versión).

## Licencia

MIT
