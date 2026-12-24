# Instalar y jugar

> **Para:** jugadores · **Necesitas:** R.U.S.E. de Steam, instalado · **Tiempo:** 5 minutos

**La versión corta:** descarga **RUSE-Launcher-Setup** de la página de versiones, ejecútalo, abre **RUSE Launcher**,
marca los mods que quieras en **Todos los mods**, pulsa **Añadir a un conjunto de mods** y luego **Jugar**.
Cada paso de abajo dice exactamente dónde hacer clic.

Solo necesitas **RUSE Launcher** para jugar con mods. **RUSE Studio** sirve para crearlos (consulta el final de esta
página).

## Paso 1: Descarga el Launcher

1. Abre la página de [versiones del launcher](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/launcher-v1.0.4.0).
2. Es *RUSE Launcher 1.0.4.0*, el Launcher más reciente.
3. Baja hasta **Assets**, debajo de ella, y haz clic en **RUSE-Launcher-Setup-1.0.4.0.exe** (el número de versión
   cambia; coge el `.exe` que empieza por `RUSE-Launcher-Setup`). Tu navegador lo descarga.

Los demás archivos de ahí (`RUSE-Launcher-notes.json`, *Source code*) no hacen falta.

## Paso 2: Instálalo

1. Abre el archivo que descargaste (normalmente en tu carpeta **Descargas**).
2. **¿«Windows protegió su PC»?** Haz clic en **Más información** y luego en **Ejecutar de todas formas**. La aplicación
   es nueva para la comprobación de reputación de Windows.
3. Avanza por el instalador. Deja marcada **Guardar una copia limpia de los archivos del juego**: las aplicaciones nunca
   cambian la carpeta de tu juego salvo que les pidas restaurarla desde esta copia, pero otros gestores de mods y los
   cambios a mano sí pueden, y cada juego con mods se construye a partir de esos archivos. La copia se hace la primera
   vez que se abre la aplicación (unos minutos, más o menos el mismo espacio en disco que el juego).
4. Inicia **RUSE Launcher** (menú Inicio, o el acceso directo del escritorio). La primera vez, **Elige tu idioma**:
   cualquiera de once, los diez del juego y el persa (فارسی); **Idioma**, lo primero tras el engranaje de arriba a la derecha, lo cambia cuando quieras; cada ruta de **Ajustes** de abajo empieza en ese engranaje.
   Encuentra R.U.S.E. por sí solo a través de Steam.
   Si dice que no puede: **Ajustes > Carpeta del juego > Elegir carpeta…** y elige la carpeta que contiene `RUSE.exe`
   (normalmente `C:\Program Files (x86)\Steam\steamapps\common\R.U.S.E`).

> [!IMPORTANT]
> **R.U.S.E. 2.0 funciona solo con una copia del juego que tengas en Steam.** Antes de que empiece un juego con mods, el
> Launcher y el Studio comprueban la carpeta del juego: el registro de Steam de R.U.S.E. instalado ahí, el propio
> archivo de Steam que hay en ella, y que no haya archivos que hagan funcionar el juego sin Steam. Si no pueden
> confirmarlo, un cuadro dice por qué y qué hacer (Jugar sigue desactivado hasta entonces): consulta
> [[Cuando algo sale mal|Cuando-algo-sale-mal]].

**La primera vez que se abre**, la aplicación muestra nuestros **términos de uso y aviso de privacidad**: léelos y haz clic en **Aceptar y continuar**. Puedes volver a leerlos cuando quieras en **Ajustes > Términos, créditos y licencias**. Si a Windows le falta **Microsoft WebView2** (la ventana de la aplicación lo necesita), se ofrece, nunca se impone: una casilla marcada en el instalador, una pregunta Sí/No al abrir la aplicación y una tarjeta en **Ajustes**.

## Paso 3: Consigue mods

**De nuestra lista (lo más fácil):** cada mod de nuestra lista es una fila en **Todos los mods**. Marca los que quieras y
pulsa **Añadir a un conjunto de mods**; con uno de tus conjuntos elegido arriba, la marca basta para meter un mod en él.
Un mod que aún no está en tu PC se descarga primero y se comprueba con la lista.

**De un archivo que alguien compartió:** haz clic en **Añadir un archivo de mod…** y elige el archivo, o arrástralo a
la ventana. El Launcher admite:
- `.rdepot`: hecho con RUSE Studio (un mod del Studio de antes de la 1.0 termina en `.rusemod` y también se acepta);
- `.rmod`: un mod más antiguo, rehecho en la nueva forma al añadirlo (tu archivo no se cambia);
- `.zip`: una carpeta de mod comprimida.

Primero comprueba el archivo: un archivo que no es un mod, o que contiene un programa, se rechaza indicando el motivo.

**Un mod antiguo que viene como archivos propios del juego** (paquetes `.dat` que te dijeron que copiaras en la carpeta
del juego): haz clic en **Convertir un mod antiguo…**, elige su carpeta, dale un nombre y haz clic en **Convertir y
añadir a la biblioteca**. La carpeta de tu juego no se toca.

Una descarga que llega cortada o pierde la conexión se intenta una vez más, y una que falla no detiene el resto de una instalación de varios mods.

## Paso 4: Elige a qué jugar

1. Un **conjunto de mods** son los mods con los que juegas juntos, en orden. Haz clic en **Nuevo conjunto de mods…** (en la lista de arriba),
   marca sus mods en **Todos los mods** y ponlos en orden a la izquierda (cuando dos mods cambian lo mismo, gana el de más abajo).
2. Si dos mods no se pueden jugar juntos, el Launcher dice cuáles y por qué, antes de que juegues.

## Paso 5: Juega

Elige tu conjunto de mods y pulsa **Jugar**. La primera vez, el Launcher construye una copia con mods del juego (un
minuto o así); después, solo lo que cambió. Luego R.U.S.E. se inicia, con tus mods.

**R.U.S.E. 2.0 en dorado** está desactivado hasta que lo actives: hasta entonces tu juego conserva su propio título y el
vídeo del logo de Eugen. Para activarlo, marca **Usar el título dorado y la introducción de R.U.S.E. 2.0** en **El
título del juego**, en **Ajustes** (el acuerdo que el Launcher muestra al abrirse por primera vez también tiene una
casilla para ello). El juego entonces se abre con una escena de batalla, con mods o sin ellos, y su menú principal, sus
menús y sus pantallas de carga llevan el título dorado. Se hace en tu PC a partir de los archivos de tu propio juego y de una imagen que viene con las aplicaciones, la primera vez (unos minutos, una sola vez).

**Original** (sin mods) también es nuestra copia: **Jugar** construye una copia sencilla del juego con RUSE Guard dentro. Para jugar a R.U.S.E. sin nuestras aplicaciones, inícialo desde Steam.

> [!NOTE]
> Iniciar R.U.S.E. desde **Steam** inicia el juego **sin** mods, como siempre. Para jugar con mods, inícialo con
> **Jugar** en el Launcher. Jugar nunca cambia tu instalación de Steam.

## Actualizaciones

El Launcher busca una versión nueva cada vez que arranca: haz clic en **Actualizar ahora** cuando te ofrezca una. Si la
actualización falla con "certificate verify failed", descarga el `RUSE-Launcher-Setup` más reciente del Paso 1 en tu
navegador y ejecútalo: se instala sobre el antiguo y conserva tus mods.

**Actualizaciones obligatorias:** una actualización marcada como obligatoria (una importante, como una corrección de seguridad) no se puede omitir. Un cuadro cubre el Launcher y la actualización se instala sola; luego el Launcher se vuelve a abrir. Hasta que esté instalada, **Jugar** sigue desactivado. Sin Internet, el cuadro lo dice: conéctate y pulsa **Reintentar**. El Studio hace lo mismo, con **Probar en el juego**.

Una actualización solo se instala cuando lleva nuestra firma. Si el Launcher o el Studio dice que no se pudo confirmar
una versión nueva, no la instales a mano salvo que lo digamos en nuestro Discord; espera a la siguiente actualización.

**La comprobación de actualizaciones** espera a que hayas aceptado los términos. Si una descarga falla tres veces, la aplicación deja de intentarlo por sí sola y te lleva a la página de la versión: descarga allí el Setup (paso 1) y ejecútalo.

**Desinstalar** pregunta si borrar también los ajustes y los datos de las aplicaciones (la respuesta empieza en No). Mientras la otra aplicación siga instalada, no pregunta nada y no borra nada.

## ¿Problemas?

| Lo que ves | Qué hacer |
|---|---|
| «Windows protegió su PC» | **Más información** y luego **Ejecutar de todas formas** (Paso 2). |
| El Launcher no encuentra R.U.S.E. | **Ajustes > Carpeta del juego > Elegir carpeta…**, la carpeta con `RUSE.exe`. |
| "certificate verify failed: unable to get local issuer certificate" | Consigue el Launcher 0.4.8.4 o más reciente (Paso 1); consulta [[Cuando algo sale mal|Cuando-algo-sale-mal]]. |
| "unable to get issuer certificate" o «este PC no confía en el certificado de seguridad del sitio» al instalar mods | Consigue el Launcher 0.4.8.9 o más reciente (Paso 1), o descarga el mod en tu navegador y usa **Añadir un archivo de mod…**; consulta [[Cuando algo sale mal|Cuando-algo-sale-mal]]. |
| El juego empieza sin mis mods | Inícialo con **Jugar** en el Launcher, no desde Steam. |
| Mis amigos no pueden unirse a mi partida | Todos necesitan los mismos mods en el mismo orden: [[Jugar con amigos|Jugar-con-amigos]]. |
| «JUGAR espera: estos mods ejecutan scripts dentro del juego» | Haz clic en **Confío en este mod** junto a cada mod, solo si confías en quien lo hizo. |
| «Jugar se detuvo por … error(es) en los mods del conjunto» | La lista nombra el mod. Quítale la marca o actualízalo, pulsa **Jugar** otra vez y avisa a quien lo hizo. |
| Un código de error, como `PLAY-05` | [[Códigos de error|Error-Codes]] dice qué significa. |
| Cualquier otra cosa | [[Cuando algo sale mal|Cuando-algo-sale-mal]], o pregunta en [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) o en el [Discord](https://discord.gg/h54t5baNsC). |

## Linux y Steam Deck (con Proton)

Cuando la ventana propia de una aplicación no puede mostrar sus páginas (con Proton se queda azul, porque WebView2 de
Microsoft no arranca ahí), la aplicación se abre en tu navegador web, y un pequeño cuadro lo indica: deja el cuadro
abierto mientras juegas, y ciérralo para cerrar la aplicación. Aún no probado en Linux: cuéntanos cómo va en
[Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).

## Crear mods: RUSE Studio

1. Abre la página de [versiones del studio](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/studio-v1.0.4.0). Es
   *RUSE Studio 1.0.4.0*, el Studio más reciente.
2. En **Assets**, haz clic en **RUSE-Studio-Setup-1.0.4.0.exe** (la versión más reciente) y ejecútalo como en el Paso 2.
3. Inicia **RUSE Studio** y luego sigue [[Tu primer mod|Tu-primer-mod]] (10 minutos).

**Siguiente:** [[Jugar con amigos|Jugar-con-amigos]]

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Install-and-Play]]
