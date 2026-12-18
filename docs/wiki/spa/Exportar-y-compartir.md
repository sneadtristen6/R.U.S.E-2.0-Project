# Exportar y compartir

> **Para:** modders · **Necesitas:** RUSE Studio y un mod terminado · **Tiempo:** 5 minutos

## 1. Exportar

1. Abre el menú **Mod** y elige **Exportar mod…**.
2. Rellena la **versión** (tres números, como `1.0.0`), tu nombre y una línea sobre lo que hace el mod.
3. Elige dónde guardarlo. El Studio construye el mod una vez sobre tu juego, para anotar la versión del juego con la que
   se hizo y su **huella** (un código corto que es el mismo para todos los que tienen los mismos mods), y luego guarda
   un solo archivo: `<your-mod>-<version>.rdepot`.

Ese archivo es todo lo que necesita un jugador: lo añade en RUSE Launcher ([[Instalar y jugar|Instalar-y-jugar]]).

**Mods de mapas grandes:** un mapa cambiado por todas partes puede hacer que la construcción tarde minutos en calcularse
(por dónde pueden ir las unidades en el terreno que abriste, por ejemplo). Esa espera la haces una vez. La exportación
pone en el archivo lo que calculó la construcción, así que la primera construcción de un jugador es más corta. Solo
contiene nuestros propios números, nunca un archivo del juego, y está bloqueado con el propio archivo del juego para
ese mapa: solo se abre en un PC que tiene el juego. Por ahora solo el movimiento; aún no visto en el juego.

Cuando termina la exportación, el Studio abre **Comparte tu mod** con el tamaño del archivo, su suma de comprobación
SHA-256 y su entrada para la lista, listos para copiar. Puedes volver a abrirlo cuando quieras desde el menú **Mod**
(**Compartir tu mod…**).

**Qué va dentro:** el README, los créditos, la licencia y la carpeta `docs` de tu mod se empaquetan con él, y tu nombre de usuario de Windows completo se quita del README. Un mod demasiado grande para el Launcher se rechaza antes de empaquetar nada. Si la exportación reemplaza un archivo, dice cuál. Si un archivo de la copia anterior del mod en la biblioteca del Launcher está abierto en otro programa, la exportación termina igualmente, dice que el mod no se añadió a la biblioteca y nombra el archivo que hay que cerrar.

## 2. Compartir: añádelo a los mods compatibles

¿Has hecho un mod? Añádelo a la lista y pasa a ser colaborador. La pestaña **Mods compatibles** de RUSE Launcher muestra
los mods de la lista de [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods), y los jugadores los
instalan con un clic (a los jugadores nuevos se les ofrecen la primera vez que inician el launcher):

1. Sube el `.rdepot` (lo más fácil es una GitHub Release: la de tu propio repositorio, o la de la lista).
2. Abre una pull request en [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods) que añada la entrada
   de tu mod a `index.toml`: pega la entrada que muestra Comparte tu mod y pon el enlace del archivo en `download`. El
   tamaño y el SHA-256 deben ser los que mostró la exportación: el launcher rechaza una descarga que no coincide, así
   que nadie puede cambiar tu archivo por otro.
3. O publícalo en [Discussions > Mods & maps](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) con una
   captura de pantalla y lo que cambia (arrastra el `.rdepot` a la publicación), y se añade a la lista por ti.

Un truco o una herramienta de prueba (unidades gratis, construcción instantánea...) recibe la etiqueta `"cheat"`: el
launcher lo muestra en su propio grupo, «Herramientas de prueba sin conexión (opcional)», y nunca lo marca ni lo descarga
salvo que lo haga el jugador. Una versión nueva es un archivo nuevo con un número de versión nuevo: un archivo
publicado nunca cambia.

El formato exacto de la entrada:
[MOD_FORMAT.md, sección 15](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/docs/MOD_FORMAT.md#15-the-mod-index-supported-mods).

## Editar un mod instalado

En el menú Mod del Studio, **Editar un mod instalado…** lista cada mod que tiene el Launcher (con un cuadro de
búsqueda). El tuyo abre su proyecto. El de otra persona se convierte en una copia tuya con un nombre propio (no puede
llevar el nombre del original): tus cambios van en ella, y una actualización del original nunca los borra.

## Mostrar la carpeta de un mod, o eliminar un mod

En el menú Mod del Studio, **Mostrar la carpeta de este mod** abre la carpeta del mod que estás editando, y **Eliminar un mod…** lista tus mods y cambios de mapas: **Eliminar** manda uno a la Papelera de reciclaje (puedes recuperarlo desde allí) y, si lo marcas, también su copia en el Launcher. Una carpeta que abriste desde otro sitio solo se quita de la lista. **Ajustes → Dónde están tus archivos** muestra dónde se guarda todo ([[Carpetas y archivos de un mod|Carpetas-y-archivos-de-un-mod]]). En RUSE Launcher, **Quitar** manda también un mod de la biblioteca a la Papelera de reciclaje, y **Mostrar en la carpeta** abre su carpeta.

## Qué puede contener un mod

En algunos casos pueden cambiarse datos del juego, pero eso es en tu copia del juego: un mod cambia los datos (números,
textos, mapas, modelos, texturas) de la copia con mods que construyen las aplicaciones, y algunos mods cambian allí los
propios scripts del juego, como los scripts de misión que guarda el Studio. Esos scripts se ejecutan dentro del juego y
pueden hacer todo lo que él puede, así que instálalos solo de autores en los que confíes
([SECURITY.md](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/SECURITY.md)). Las dos aplicaciones
rechazan los programas (`.exe`, `.dll`, scripts que se ejecutan en un PC).

## Buenas prácticas

- Conserva la carpeta de tu mod: el `.rdepot` es para los jugadores, la carpeta es lo que edita el Studio.
- Di en tu publicación qué otros mods necesita el tuyo o con cuáles choca.
- Da crédito a las personas en cuyo trabajo te basas.

## Si Probar en el juego se detiene

- **«La prueba se detuvo por … error(es) en tus mods»:** cada error está en la lista, con un botón que lo corrige cuando lo hay. Corrígelo ahí y prueba de nuevo.
- **R.U.S.E. sigue abierto desde la última prueba:** cierra el juego y prueba de nuevo. Si no lo ves, **Solucionar problemas** lo encuentra.
- **El juego se cierra solo:** deshaz tu último cambio y prueba de nuevo, para ver si era ese.
- **Un código de error como `BLD-218`, u otra cosa:** [[Códigos de error|Error-Codes]] y [[Cuando algo sale mal|Cuando-algo-sale-mal]].

---

[[Manual de campaña|Manual-de-campaña]] · [[English|Export-and-Share]]
