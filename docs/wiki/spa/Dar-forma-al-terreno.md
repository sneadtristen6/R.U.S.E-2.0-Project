# Dar forma al terreno

> **Para:** modders · **Necesitas:** RUSE Studio 0.7.2 y un mod · **Probado en el juego:** las unidades circulan por el
> terreno editado y reciben órdenes allí

## Abre el mapa

1. Pestaña **Mapas**, elige el mapa a la izquierda (el botón **«** pliega la lista para tener más espacio).
2. Mira alrededor: arrastra para girar, arrastra con el botón derecho para mover, la rueda para hacer zoom (teclas:
   [[Teclas de la vista de mapa|Teclas-de-la-vista-de-mapa]]).
3. En la barra de abajo, haz clic en **Terreno y agua**. Sus herramientas se abren sobre la barra, primero la pestaña
   **Terreno**.

## Las herramientas

| Herramienta | Para qué | Cómo |
|---|---|---|
| **Colina** | una colina redonda | un clic |
| **Elevar** / **Bajar** | levantar o rebajar, poco a poco | arrastrar |
| **Cráter** | un cráter con borde | un clic |
| **Meseta** | una colina con la cima plana | un clic |
| **Aplanar** | llevar los bultos hacia una misma altura | arrastrar |
| **Nivelar** | pintar terreno plano a la altura donde empiezas | arrastrar |
| **Suavizar** | suavizar los bordes afilados | arrastrar |
| **Rampa** | una pendiente uniforme, por ejemplo hasta una meseta | haz clic donde empieza y luego donde termina |

**Tamaño** y **Fuerza** son los deslizadores de la derecha (teclas **[ ]** y **- =**).

## Agua

Haz clic en la pestaña **Agua** (en **Terreno y agua**):

- **Agua** inunda el terreno por debajo de un nivel: la altura donde empiezas a arrastrar, más la Fuerza. Arrástrala
  a lo largo de un valle para hacer un río, o en una hondonada para hacer un lago.
- **Drenar** devuelve el agua al nivel base del mapa: allí los ríos y lagos se secan.

## Pinta el suelo con una textura (Studio 0.9.8.5)

**Todavía con fallos, úsalo bajo tu propio criterio.** En la barra de abajo, haz clic en **Pintar mapa** y luego en
**Textura**. Elige de dónde viene la textura, haz clic en una, y arrastra sobre el suelo:

- **Texturas del juego:** las texturas de suelo de los propios mapas del juego (hierba, campos, arena, nieve, roca,
  carreteras...), por grupos, con una búsqueda. Se leen de tu juego; nada de ellas va en tu mod.
- **De un mapa:** elige un mapa y haz clic en un sitio de él: un cuadrado de 320 m de su suelo se convierte en tu
  textura.
- **Tus imágenes:** **Añadir una imagen…** guarda una imagen tuya en tu mod (`files/ground`).
- **En línea (gratis):** texturas de Poly Haven y de ambientCG (CC0) y fotos aéreas de Estados Unidos (dominio
  público). Un clic descarga esa imagen en tu mod, con su crédito. Aún sin probar.
- **Este mapa:** copia el propio suelo de este mapa desde un sitio que elijas.

**Tamaño** la pone más grande o más pequeña (de un cuarto a 16 veces). Con una textura del juego, **Detalle del juego
de cerca** también pone sobre lo que pintas las calcomanías propias del juego de esa textura. Aún no visto en el
juego.

## Deshacer y empezar de nuevo

**Deshacer** (o **Ctrl+Z**) quita el último trazo; **Empezar de nuevo** quita todos los trazos de este mapa.

## Verlo en el juego

**Probar en el juego**, luego en el menú principal del juego haz clic en **BATALLAS** y elige ese mapa. El mensaje de
la parte de abajo del Studio dice cuál.

> [!TIP]
> Los acantilados empinados se ven dentados: el suelo del juego es una malla de triángulos, y un borde afilado cae
> entre ellos. Las formas anchas y suaves son las que mejor se ven.

## Si Probar en el juego se detiene

- **«La prueba se detuvo por … error(es) en tus mods»:** cada error está en la lista, con un botón que lo corrige cuando lo hay. Corrígelo ahí y prueba de nuevo.
- **R.U.S.E. sigue abierto desde la última prueba:** cierra el juego y prueba de nuevo. Si no lo ves, **Solucionar problemas** lo encuentra.
- **El juego se cierra solo:** deshaz tu último cambio y prueba de nuevo, para ver si era ese.
- **Un código de error como `BLD-218`, u otra cosa:** [[Códigos de error|Error-Codes]] y [[Cuando algo sale mal|Cuando-algo-sale-mal]].

**Siguiente:** [[Cobertura y movimiento|Cobertura-y-movimiento]]

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Shape-the-Ground]]

Si agua, un acantilado o un bloqueo para todas las unidades quedan sobre el punto de partida propio del mapa (el cuartel general de un jugador), la compilación te avisa y sigue: el juego construiría ese cuartel general donde encuentre sitio. Mueve el cuartel general de ese jugador, o despeja el terreno allí.
