# Crear una misión

> **Para:** modders · **Necesitas:** RUSE Studio 0.9.8.4 o posterior · **Tiempo:** 20 minutos para la primera

Una **Operación** nueva o un **capítulo de campaña** nuevo que crees en el Studio puede jugar una misión propia: sus
bandos, sus objetivos, lo que pasa y cuándo (eventos) y sus propios movimientos de cámara. Todo está en el lado
**Escenario** de la pantalla del mapa.

## 1. Crea el mapa

1. Pestaña **Mapas**: elige una Operación o un capítulo de campaña en la lista y haz clic en **Duplicar mapa**.
2. **Cuál copiar:** la Operación o el capítulo. **Partir de:** el mapa tal como está, o **Terreno en blanco** (terreno
   llano, sin nada encima: empieza con una misión propia, porque la misión copiada necesita las cosas propias del mapa).
3. Dale un nombre. La copia juega la misión que copia hasta que le des una propia.

## 2. Cambia a Escenario

Al principio de la barra de la pantalla del mapa, elige **Escenario** (junto a **Mapa**). Las cosas propias del mapa
(suelo, edificios, carreteras) se ven atenuadas y no se pueden agarrar por accidente; vuelve a **Mapa** para cambiarlas.

## 3. Dale una misión

Haz clic en **Misión** y luego en **Darle una misión propia**. Empieza con los **Bandos** de la misión copiada (una
misión conserva tantos bandos humanos como la que copia).
- **Límite de tiempo** (en minutos, 0 para ninguno) y lo que pasa cuando se acaba (derrota, victoria o nada).
- **Cómo se gana:** con todos los objetivos principales cumplidos, o solo con la victoria de un evento.
- **Bandos:** la nación, la dificultad y el dinero de cada bando, y si lo juega el ordenador.
- **Movimiento de cámara inicial:** un movimiento de cámara que se reproduce mientras carga la misión.

## 4. Lugares, unidades y grupos

- **Añadir un punto o una zona:** puntos con nombre y zonas redondas o cuadradas que usan los objetivos y los eventos.
- **Añadir unidad:** unidades colocadas al principio. Dales un nombre de **Grupo** para darles órdenes en los eventos o
  para que destruirlas sea un objetivo.
- **Añadir inicio del cuartel general:** dónde empieza el cuartel general de un jugador (en un mapa en blanco los
  colocas todos; Probar en el juego espera hasta que lo hayas hecho).

## 5. Objetivos

**Objetivos > Añadir objetivo.** Cada objetivo es **principal** (cuenta para la victoria) o de **bonificación**, con su
texto (en inglés; los otros nueve idiomas, tras *Otros idiomas*; los vacíos muestran el inglés) y cómo se cumple:
- una unidad del jugador llega a una **zona** (los camiones y los edificios no cuentan);
- un **grupo** es destruido;
- ha pasado un **tiempo**;
- un **evento** lo cumple.
Un objetivo se muestra al principio, o cuando un evento lo muestra.

## 6. Eventos: Cuándo → Hacer

**Eventos > Añadir evento.** **Cuándo:** al principio, tras un tiempo (repitiéndose si quieres), cuando las unidades de
un bando entran en una zona, cuando un grupo es destruido o cuando se cumple un objetivo. **Luego** sus pasos, en orden:
un mensaje, traer unidades, mover un grupo por unos puntos, atacar a otro grupo, defender una zona, un ataque de
artillería, un bombardeo, paracaidistas, un movimiento de cámara, dar dinero a un bando, mostrar o cumplir un objetivo,
victoria, derrota, esperar, o pasar un bando al ordenador.

## 7. Movimientos de cámara

**Movimientos de cámara > Añadir movimiento de cámara**, luego haz clic en puntos del mapa (el cuadro de altura fija a
qué altura) y en un punto al que siga mirando (**Mirar a...**). **Reproducirlo aquí** para comprobarlo en la vista.
Úsalo como inicio de la misión, o en un evento.

## 8. Pruébala

El cuadro bajo las bandejas (**Antes de Probar en el juego**) lista todo aquello en lo que se detendría la
construcción. Luego **Probar en el juego**: tu misión está en su propia entrada de menú.

## Lo que se ha visto en el juego

Visto: el propio movimiento de cámara de la misión al empezar, el panel de objetivos, los objetivos por zona, por un
grupo destruido y tras un tiempo, unidades traídas, movimientos, ataques, defender una zona, un ataque de artillería, un
bombardeo, eventos que se repiten, dinero dado, un bando pasado al ordenador, la victoria en una Operación y en un
capítulo. Aún sin probar: paracaidistas, un movimiento de cámara lanzado por un evento, eventos en una zona o por un
grupo destruido, un objetivo cumplido por un evento, más de un bando humano.

**Terreno en blanco todavía tiene fallos:** úsalo bajo tu propio criterio, y cuéntanos lo que encuentres.

## Si Probar en el juego se detiene

- **«La prueba se detuvo por … error(es) en tus mods»:** cada error está en la lista, con un botón que lo corrige cuando lo hay. Corrígelo ahí y prueba de nuevo.
- **R.U.S.E. sigue abierto desde la última prueba:** cierra el juego y prueba de nuevo. Si no lo ves, **Solucionar problemas** lo encuentra.
- **El juego se cierra solo:** deshaz tu último cambio y prueba de nuevo, para ver si era ese.
- **Un código de error como `BLD-218`, u otra cosa:** [[Códigos de error|Error-Codes]] y [[Cuando algo sale mal|Cuando-algo-sale-mal]].

**Siguiente:** [[Editar un escenario|Editar-un-escenario]] · [[Exportar y compartir|Exportar-y-compartir]]

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Make-a-Mission]]
