# Cómo leer un código de Comprobación multijugador

> **Para:** jugadores · **Necesitas:** dos códigos de partida que no son iguales · **Tiempo:** 5 minutos

Nunca tienes que leer un código tú mismo. Pega el de tu amigo en **Comprobación multijugador**, haz clic en **Comparar**, y la respuesta dice qué difiere. Esta página es para quien quiera verlo con sus propios ojos.

Este es el código de un juego con dos mods, R.U.S.E. Reforged 1.1.0 y Pinnacle Map Pack 1.0.0, hecho con el Launcher 1.0.2.5:

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Aquí está otra vez con un espacio entre sus partes:

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## Las partes, de izquierda a derecha

| Parte | Aquí | Qué significa |
|---|---|---|
| 1. El principio | `RUSE2:` | Es un código de partida de R.U.S.E. |
| 2. La forma, 2 caracteres | `0C` | Cómo está escrito el código. `0C` es la del Launcher 1.0.2.5. Los códigos del Launcher 1.0.2.4 empiezan por `08`, `09`, `0A` o `0B`, y no se pueden comparar con el tuyo. |
| 3. La versión del juego, 6 caracteres | `0QGW2P` | La versión de R.U.S.E. que instaló Steam, aquí 24670294. |
| 4. La huella, 16 caracteres | `58HKWCHABQBYFSPV` | Una comprobación hecha con cada archivo de tu juego con mods que decide cómo se juega. **Solo esta parte decide si tenéis el mismo juego.** |
| 5. Los mods | `0887…2000` | Cuántos mods hay, y luego el nombre y la versión de cada uno, en el orden de tu conjunto. |
| 6. La versión elegida en Steam | justo antes del final | Normalmente «public», la que recibe todo el mundo. |
| 7. El final, los últimos 7 caracteres | `Z6CNGK4` | Detecta errores al escribir y códigos cortados. |

El código va muy apretado, así que las partes 5 y 6 no se pueden leer letra por letra: el nombre de un mod no está ahí como palabra, y un carácter puede pertenecer a dos partes. Las partes 1 a 4 están siempre en el mismo sitio: esas sí puedes compararlas a simple vista.

## Dos códigos, uno junto al otro

Pon un código debajo del otro y mira desde la izquierda:

| Qué difiere | Qué significa | Qué dice Comparar |
|---|---|---|
| Nada en la huella | El mismo juego, aunque la parte de los mods difiera porque los tenéis en otro orden. | «Mismo juego: podéis jugar juntos.» |
| Los 2 caracteres de la forma | Uno de vosotros tiene un Launcher más antiguo. | «Este código para unirse lo hizo una versión anterior de la aplicación: tu amigo tiene que actualizar la aplicación, pulsar Jugar una vez y enviarte el código nuevo.» |
| Los 6 caracteres de la versión | Tenéis versiones distintas de R.U.S.E. | «Tienes la versión 24670294 (public) de R.U.S.E.; tu amigo tiene la versión 24687178 (compat-5). Los dos necesitáis la misma. En Steam: clic derecho en R.U.S.E., luego Propiedades, Versiones y betas del juego, y elegid los dos la misma.» |
| La parte de los mods | Otro mod, u otra versión de un mod. Otra versión cambia solo uno o dos caracteres en el trozo de ese mod. | «r-u-s-e-reforged: tú tienes 1.1.0, ellos tienen 1.0.3.» o «Ellos tienen ruse-pinnacle-map-pack-v1 1.0.0; tú no.» |
| Solo la huella y el final | Los mismos mods y la misma versión del juego, pero al menos un archivo no es igual. | «Mismos mods y versiones, pero los archivos de los juegos son distintos.» |

Por ejemplo, este código difiere del de arriba solo en la huella y en el final (inventado para mostrarlo):

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **Los mismos mods en otro orden pueden ser otro juego:** cuando dos mods cambian lo mismo, gana el de más abajo. Ponedlos primero en el mismo orden.
- **La huella no puede decir qué archivo es.** Un solo archivo cambiado cambia toda la huella. **Guardar mi lista de archivos** y **Abrir la lista de mi amigo** nombran los archivos: mira [[Jugar con amigos|Jugar-con-amigos]].
- **El final cambia siempre que cambia algo antes**, así que un final distinto por sí solo no dice nada.
- **Lo que no hay en un código:** tu nombre, tu cuenta de Steam, las carpetas de tu PC ni tus ajustes.

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Read-a-Join-Code]]
