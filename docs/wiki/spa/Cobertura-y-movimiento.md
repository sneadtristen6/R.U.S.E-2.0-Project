# Cobertura y movimiento

> **Para:** modders · **Necesitas:** RUSE Studio 0.7.2 y un mod · **Probado en el juego:** la infantería sobre
> cobertura pintada queda oculta; las unidades planean su ruta rodeando el terreno bloqueado

Dos capas invisibles deciden cómo se juega un mapa: la **cobertura** (dónde se esconden las unidades) y el
**movimiento** (adónde pueden ir las unidades).

## Cobertura: haz un pueblo o un bosque donde se escondan las unidades

1. En la barra, haz clic en **Cobertura y movimiento** (su pestaña **Cobertura**). El mapa se pone verde donde las unidades quedan ocultas hoy (los bosques y pueblos del mapa).
2. Elige una herramienta:
   - **Cobertura** pinta terreno donde esconderse (arrastrando);
   - **Descubrir** la quita (arrastrando): el terreno por el que pasa queda rayado en blanco, incluso donde no había
     cobertura que quitar;
   - **Pueblo** pone cobertura alrededor de cada edificio del pueblo en el que haces clic. Apunta primero a un pueblo:
     aparece un anillo en cada edificio que cubrirá, con la cuenta junto al puntero. **Tamaño** fija hasta dónde
     llega alrededor de cada edificio.
3. Tras cada trazo, una línea junto al puntero dice lo que cambió para las unidades («Cobertura quitada en
   12.000 m²», o «Aquí no hay cobertura que quitar»).
4. Marca **Cobertura** arriba del mapa para que el verde siga a la vista mientras usas otras herramientas.

> [!NOTE]
> Los edificios y árboles colocados no esconden unidades por sí solos. Después de colocar un pueblo, haz clic en él
> con **Pueblo**.

## Movimiento: cierra terreno a las unidades

1. Marca **Adónde van las unidades** arriba del mapa:
   - **rojo**: ninguna unidad puede ir allí (agua, acantilados, fuera del mapa);
   - **amarillo**: solo infantería (bosques);
   - **morado**: solo vehículos.
2. En la barra, haz clic en **Cobertura y movimiento**, luego en la pestaña **Movimiento**, y arrastra:
   - **Bloquear**: no pasa ninguna unidad (un muro, un campo de minas, un acantilado que hiciste);
   - **Bloquear infantería**: los vehículos siguen pasando;
   - **Bloquear vehículos**: la infantería sigue pasando, como en un bosque;
   - **Abrir**, **Abrir a la infantería**, **Abrir a los vehículos**: dejan entrar a las unidades en terreno del que
     el mapa las mantiene fuera (lo contrario de Bloquear).
3. El terreno por el que pasa un trazo de Bloquear o de Abrir queda rayado: azul donde las unidades pueden ir; rojo,
   amarillo o morado donde está cerrado. Junto al puntero, cada trazo dice cuánto cerró o abrió, o que allí no cambió
   nada.

Las unidades planean su ruta rodeando el terreno bloqueado. Los edificios que colocas también bloquean a las unidades
(ver [[Colocar edificios y árboles|Colocar-edificios-y-árboles]]).

## Si Probar en el juego se detiene

- **«La prueba se detuvo por … error(es) en tus mods»:** cada error está en la lista, con un botón que lo corrige cuando lo hay. Corrígelo ahí y prueba de nuevo.
- **R.U.S.E. sigue abierto desde la última prueba:** cierra el juego y prueba de nuevo. Si no lo ves, **Solucionar problemas** lo encuentra.
- **El juego se cierra solo:** deshaz tu último cambio y prueba de nuevo, para ver si era ese.
- **Un código de error como `BLD-218`, u otra cosa:** [[Códigos de error|Error-Codes]] y [[Cuando algo sale mal|Cuando-algo-sale-mal]].

**Siguiente:** [[Trazar carreteras|Trazar-carreteras]]

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Cover-and-Movement]]
