# Cartas de engaño y edificios para ellas

> **Para:** modders · **Necesitas:** RUSE Studio 1.1.0.0 o posterior y un mod · **Lleva:** unos diez minutos

Cartas de engaño propias, límites a cuántas veces se puede poner un engaño, y edificios que cambian los engaños o los
desbloquean. Al final está lo que se ha visto en el juego y lo que aún no se ha probado.

## Crear un engaño

Abre la pestaña **Naciones** y luego **Cartas de engaño**. En **Cartas de engaño del mod**, empieza con **A partir de una carta lista…** o
**Carta vacía**, ponle un nombre y elige lo que hace con **Añadir efecto**: busca una palabra o haz clic en
un tema. Un engaño puede hacer hasta 8 cosas. **Combinar** crea un engaño nuevo a partir de dos de los tuyos; los
dos antiguos se quedan. Cada nación tiene sitio para tres engaños de este tipo en una partida, de todos los mods juntos.

**Fallo conocido:** más de 2 efectos en una carta de engaño pueden fallar en una partida. De momento, quédate en 2.

## Los marcadores falsos y el edificio señuelo

- **Marcadores falsos**: los jugadores enemigos ven los marcadores de tus unidades en otro punto del sector. Las
  unidades siguen donde están, y tú también ves los marcadores falsos. Vale para unidades de tierra; una que el enemigo
  ha identificado se muestra donde está. Los jugadores del ordenador no se dejan engañar.
- **Edificio administrativo señuelo**: un camión sale de tu cuartel general y construye un edificio administrativo que es pura
  apariencia. No da dinero, el enemigo puede tomarlo, y desaparece cuando termina el efecto.

Los dos necesitan un pequeño cambio en el programa del juego. La aplicación lo pone solo en tu copia modificada del
juego, nunca en el juego de tu carpeta de Steam.

## Límites

En un engaño, en **¿Cuándo se puede poner?**:

- **Veces por batalla**: cuántas veces puede ponerlo un jugador en una batalla.
- **Segundos entre dos**: cuánto espera el jugador antes de volver a ponerlo.

La tabla de las cartas de engaño del juego tiene los mismos dos: **Veces por batalla** y **Espera (s)**. Una
casilla vacía significa sin límite.

## Edificios que cambian los engaños

Más abajo en la página, en **Edificios para los engaños**: empieza con **Edificio listo** o **Edificio vacío**. Es una copia del
edificio administrativo de cada nación, en el mismo menú de construcción, pero por sí mismo no da dinero. Tú eliges:

- **Nombre**, **Precio en $**, **Lugar en el menú** y **Máximo por bando**;
- lo que hace mientras esté en pie, con **Añadir algo que hace**: **Mis cartas de engaño llegan antes**, **Las cartas de engaño del enemigo llegan más tarde** o
  **Da dinero**, con cuánta fuerza, y cuántos de ellos cuentan;
- qué naciones pueden construirlo, y si lo hacen los jugadores del ordenador.

Haz clic en **Guardar edificio** cuando termines.

## Un engaño que necesita un edificio

Guarda primero el edificio. Luego abre el engaño y, en **¿Cuándo se puede poner?**, elige el edificio en **Necesita un edificio** y
cuántos hacen falta. El engaño solo aparece mientras el jugador los tenga.

## Lo que se ha visto en el juego

Visto, en partidas contra jugadores del ordenador en un solo PC: dos edificios de este tipo construidos desde el menú de
construcción, un engaño desbloqueado por uno de ellos y de vuelta tras su espera, los marcadores falsos y el edificio
señuelo.

Aún sin probar en el juego: cuánto antes o después llegan las cartas con un edificio, el dinero de un edificio,
**Sin engaños enemigos aquí**, **Cartas de engaño al momento**, **Cartas de engaño antes o después**, **Veces por batalla**, y todo esto con dos jugadores en dos PC.
Prueba tu mod antes de compartirlo.

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Ruse-Cards-and-Buildings]]
