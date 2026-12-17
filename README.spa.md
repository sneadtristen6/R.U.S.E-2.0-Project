<div align="center">

# R.U.S.E. 2.0

**[Licencia de RUSE Studio y RUSE Launcher](LICENSE)**

**Construye el campo de batalla y luego lucha en él.**

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.ger.md) · [Italiano](README.ita.md) · **Español** · [Polski](README.pol.md) · [Русский](README.ru.md) · [Čeština](README.cz.md) · [日本語](README.jpn.md) · [简体中文](README.sc.md) · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="R.U.S.E. 2.0: un mapa estratégico detallado con un río, un puente, carreteras y marcadores de unidades" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="Descargar RUSE Launcher"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="Descargar RUSE Studio"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="Apoyar en Patreon"></a>

<sub>Windows. Necesita R.U.S.E. en Steam. Los mods van a una copia aparte, nunca a tu instalación de Steam.</sub>

</div>

> R.U.S.E. es un juego desarrollado y publicado por Eugen Systems. R.U.S.E. 2.0 es un proyecto gratuito de fans. No está
> hecho, aprobado ni respaldado por Eugen Systems, ni tiene relación con Valve. Necesitas tu propia copia de R.U.S.E.

> [!TIP]
> **Instalar y jugar (5 minutos):**
> 1. Abre las [versiones del Launcher](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe), toma
>    la más reciente (marcada **Latest**) y, en **Assets**, haz clic en `RUSE-Launcher-Setup-<version>.exe`.
> 2. Ejecútalo. Si Windows dice "Windows protegió su PC": **Más información** y luego **Ejecutar de todas formas**.
> 3. Abre **RUSE Launcher**: encuentra R.U.S.E. solo, a través de Steam.
> 4. Elige cómo jugar: **Vanilla** para el juego intacto, **R.U.S.E. 2.0** para el juego con el modo Conquista, o un
>    conjunto de mods tuyo (marca los mods que quieras en **Todos los mods** y luego **Añadir a un conjunto de mods**).
> 5. Pulsa **Jugar**.
>
> Cada paso, y qué hacer si algo sale mal: **[Instalar y jugar](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Instalar-y-jugar)**.
> Para hacer mods, consigue **RUSE Studio** del mismo modo en las
> [versiones del Studio](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe).

## Qué es R.U.S.E. 2.0

**R.U.S.E. 2.0 es una plataforma de mods gratuita, hecha por fans, para R.U.S.E. (2010)**, el juego de estrategia en tiempo real de Eugen Systems sobre la Segunda Guerra Mundial: todo el frente sobre una mesa de mapas, y batallas que se ganan tanto con el engaño como con la fuerza. Añade mapas nuevos, unidades nuevas, un modo de guerra nuevo y el juego con mods con un solo botón, en dos aplicaciones gratuitas:

- **RUSE Launcher, para jugadores.** Elige cómo jugar o un conjunto de mods y pulsa **Jugar**. Eso es todo.
- **RUSE Studio, para modders.** Cambia cualquier unidad, crea otras nuevas con sus propios modelos 3D, construye mapas
  desde una hoja en blanco o remodela los del juego, y pulsa **Probar en el juego**.

Las dos aplicaciones están en la **versión 1.0** (Launcher 1.0.2.4, Studio 1.0.2.5). Todavía no es nuestra gran versión completa: buena parte de la 1.0 es
trabajo entre bastidores, y es la base sobre la que construimos a partir de ahora.

**RUSE Depot, nuestro propio gestor de mods.** Cada copia con mods la construye RUSE Depot, el sistema de mods de las
dos aplicaciones. Los archivos de mod terminan en `.rdepot`. Los mods `.rmod` más antiguos siguen funcionando: el
Launcher los rehace cuando los añades, y tu propio archivo nunca se cambia. Si un mod tiene un cambio que el gestor no
puede hacer, **Jugar** se detiene, nombra el mod y el cambio con palabras sencillas, y ofrece **Jugar sin este mod**.

**Dos formas de jugar en el Launcher.** **Vanilla** es el juego intacto, sin nada nuestro. **R.U.S.E. 2.0** es nuestra
vanilla oficial: el juego con el modo Conquista y nuestra propia pantalla de inicio. Tus conjuntos de mods muestran
nuestra pantalla de inicio solo si la activas en los Ajustes (el engranaje, arriba a la derecha).

**Modo Conquista (alfa).** Un modo de guerra nuevo en R.U.S.E. 2.0. Controla más de las tres zonas que el enemigo para
vaciar sus tickets; cada unidad perdida también los vacía. Unidades de 1945, 300 $ al empezar. Por ahora está en un
mapa, BATALLAS > Face-to-Face, uno contra uno, y funciona en multijugador cuando todos los jugadores tienen la misma
versión. Está en alfa: el juego del rival controlado por el ordenador todavía está en desarrollo y puede ser un problema
en algunas partidas (Blitzkrieg, por ejemplo, va rápido a por las zonas).

**Juego limpio integrado.** RUSE Guard, nuestro antitrampas: un juego construido con trampas o herramientas de prueba solo juega en multijugador y cooperativo con jugadores que tienen la misma versión, y los jugadores comparan su **Comprobación multijugador** para saber que tienen el mismo juego.

**Tu copia del juego.** Las aplicaciones solo funcionan con una copia de R.U.S.E. que poseas, y construyen en tu PC una copia aparte con mods. En algunos casos pueden cambiarse datos del juego, pero eso ocurre en tu copia del juego: esa copia con mods. Los mods cambian sus datos y algunos sus scripts; nuestras aplicaciones añaden los scripts de RUSE Guard y algunas pequeñas protecciones propias; y R.U.S.E. 2.0 y algunos conjuntos de mods también necesitan un pequeño parche del archivo del programa de esa copia. Tu instalación de Steam se queda como está, salvo que pidas al Launcher o al Studio que la restauren desde su copia de seguridad limpia.

**Gratis, en once idiomas** (los diez del juego, y el persa). Las aplicaciones tienen su propia licencia: úsalas, y crea
y comparte mods con ellas; las aplicaciones en sí siguen siendo nuestras (ver [Licencia](#licencia)).

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="R.U.S.E. en el juego: un tanque M1 Abrams de cerca, importado con RUSE Studio" width="260"><br>
      <sub><b>Un tanque propio.</b> Un M1 Abrams, modelado en otro programa 3D, en el juego.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="R.U.S.E. en el juego: biplanos, bombarderos y cazas modernos en un mismo aeródromo" width="260"><br>
      <sub><b>De la Primera Guerra Mundial a hoy.</b> Biplanos, bombarderos y cazas en un aeródromo.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="R.U.S.E. en el juego: un mensaje antiguo de RUSE Guard en una copia construida con trampas" width="260"><br>
      <sub><b>RUSE Guard.</b> Un mensaje antiguo: hoy un juego con trampas solo juega con quien tiene la misma versión.</sub>
    </td>
  </tr>
</table>

## Problemas conocidos

- Tras una partida de Conquista, una sala puede mostrar el modo de guerra "undefined". Elige un modo de guerra a mano
  antes de empezar, o la partida no tendrá unidades.
- El modo Conquista está en alfa: el juego del ordenador puede ser un problema en algunas partidas.

## Apoya el desarrollo

R.U.S.E. 2.0 es mi primer proyecto de modding, hecho en mi tiempo libre. Es gratis y seguirá siéndolo para todos. Si
quieres apoyar mi trabajo y seguir lo que pasa entre bastidores, puedes dar un apoyo único en
[mi Patreon](https://www.patreon.com/SneadTristen6). Es opcional. No es una donación benéfica (así que no desgrava), y no
compra las aplicaciones, el juego, ningún mod ni ningún derecho. No se vende nada.

| Opción | Cantidad | Agradecimiento |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 5 $ una vez | Una pequeña propina que ayuda a que el proyecto siga. |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 20 $ una vez | El nombre que elijas en la sección Above & Beyond Supporters de los créditos de GitHub y de los mods. |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 100 $ una vez | El nombre que elijas el primero en la sección Monumental Supporters de los créditos. |

El crédito es opcional: tras tu pago, envía un mensaje de Patreon con el nombre público que elijas y el permiso para
publicarlo, o sigue en el anonimato. Son pagos únicos en la tienda de Patreon: no se renuevan, y los reembolsos siguen
las reglas de Patreon.

## Qué puedes hacer con R.U.S.E. 2.0

### Unidades

- **Cambiar cualquier unidad:** precio, blindaje, velocidad, armas y cualquier otro número, con Deshacer, y luego **Probar en el juego**.
- **Cada indicador y cada número explicado**, con palabras y unidades sencillas (metros, km/h, segundos). Los
  indicadores que se sabe que bloquean el juego se detienen, con la solución.
- **Unidades nuevas:** a partir de cualquier unidad, en el menú de construcción de cualquier nación.
- **Aviones en cualquier papel**, **vehículos de reconocimiento** y **armas contra tierra, aviones o ambos**.
- **Tus propios modelos 3D:** desde Blender u otra herramienta 3D, unidades repintadas, uniformes y tarjetas de menú propios.
- **366 unidades de la Primera Guerra Mundial a hoy:** modelos gratuitos de otros autores, cada uno reconocido, a tamaño real.
- **Naciones, edificios y lo que producen**, nombres de munición y tipos de indicador propios.

### Mapas

- **Mapas nuevos** en BATALLAS junto a los del juego, desde **tierra vacía o mar abierto**.
- **Dar forma al terreno:** colinas, cráteres, mesetas, rampas, lagos y ríos secos, por los que las unidades circulan y luchan.
- **Edificios, objetos y árboles:** uno a uno, en cuadrícula, en un recuadro o a lo largo de un camino; e **Importar modelo**.
- **Map Paint:** pinta la imagen del suelo con un color, el suelo del mapa, las texturas del juego o imágenes tuyas.
- **Escenarios y misiones:** puntos de partida, unidades iniciales y misiones propias. El Studio muestra los scripts de
  un mapa y de una misión en texto claro, con nuestro propio lector.

### Las reglas del juego

- **Reglas de batalla:** dinero e ingresos iniciales, suministro, cartas de engaño y cada valor de los jugadores del ordenador, explicado.
- **172 reglas de juego más** en 16 grupos, y **cada valor y archivo** de los datos del juego, cambiados en tu mod.

### Sonido y animación: RUSE Decoy

- **Cada sonido del juego**: escuchado, más fuerte o más suave, o sustituido; música de batalla nueva.
- **Animaciones:** cambiar, ralentizar o acelerar un clip, y una biblioteca de 3.205 movimientos gratuitos (la base CMU y 100STYLE, reconocidos).

### Para jugadores

- **Un botón:** elige cómo jugar o un conjunto de mods y pulsa **Jugar**; el Launcher construye una copia aparte con mods y la inicia.
- **R.U.S.E. 2.0 en oro:** R.U.S.E. 2.0 se abre con nuestra pantalla de inicio, una escena de batalla. Tus conjuntos de
  mods la muestran solo si la activas en los Ajustes (el engranaje, arriba a la derecha); Vanilla nunca.
- **Mods de la comunidad:** cada mod de nuestra lista es una fila en **Todos los mods**, para marcar en un conjunto de mods, cada uno comprobado, los mods `.rmod` antiguos
  rehechos al añadirlos, órdenes de carga para importar y compartir, y un solucionador de problemas.
- **Se actualiza solo**, en once idiomas.

## En el juego

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="R.U.S.E. en el juego: la lista de construcción de un aeródromo, el grupo del Me 109 con cazas de la Primera Guerra Mundial" width="260"><br>
      <sub><b>Listas de construcción en grupos.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="R.U.S.E. en el juego en Blitz: una colina levantada con los pinceles del Studio, unidades subiéndola" width="260"><br>
      <sub><b>Un terreno que das forma tú.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="Pantalla de elección de mapa de R.U.S.E.: Blank Ocean, un mapa nuevo que empieza como mar abierto" width="260"><br>
      <sub><b>Mapas nuevos</b>, con sus propias imágenes de menú.</sub>
    </td>
  </tr>
</table>

## Lo que viene

- **El modo Conquista más allá de la alfa:** un mejor rival del ordenador, más mapas y más jugadores.
- **Pueblos que dibujas tú**, que el Studio llena con los edificios del juego.
- **Un lugar real como mapa:** el importador de mapas. Ya convierte parte de Utah Beach en un mapa que se abre en el
  juego, pero la playa, el agua y el suelo de cerca aún no están bien. Preferimos esperar a sacar algo a medias.
- **Montañas generadas y nuestras propias texturas de suelo de alta resolución.**

## Sobre el proyecto

**Sobre el nombre:** R.U.S.E. 2.0 es un nombre provisional. Escribimos por correo electrónico a Eugen Systems, los creadores
de R.U.S.E., cuando empezó el proyecto, y no hemos recibido respuesta. Si lo piden, el proyecto tomará un nombre
con el que estén de acuerdo. Ideas de nombre y
críticas constructivas son bienvenidas en [la discusión del nombre](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18).

**Qué hay en esta página.** Las descargas de las dos aplicaciones, esta presentación en once idiomas, el
[manual (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki), la guía del formato de mods, los términos
de uso y el aviso de privacidad, los créditos y los avisos de terceros. El código de las aplicaciones no se publica.

**Solo copias propias.** El proyecto R.U.S.E. 2.0 solo admite R.U.S.E. si lo posees. El juego solo arranca para una
cuenta de Steam que lo posee, y nuestras herramientas nunca lo eluden. No admitimos emuladores de Steam, copias piratas
ni nada que permita jugar sin poseer el juego. ¿Lo tienes de otra forma (una caja de antes de Steam) o las aplicaciones
se equivocaron? La ventana de la aplicación te da un código: abre un ticket en Discord o GitHub y te enviaremos un código de desbloqueo.

**¿Quieres ayudar?** Las aplicaciones son cerradas, pero la ayuda es bienvenida. Escribe a sneadtristen6 en
[Discord](https://discord.gg/h54t5baNsC) o por correo (sneadtristen6@gmail.com); el permiso para trabajar en las
aplicaciones se da por escrito. Los informes de errores y las ideas son bienvenidos siempre: [CONTRIBUTING.md](CONTRIBUTING.md).

**Launcher** para jugadores (latest: 1.0.2.4) &middot; **Studio** para modders (latest: 1.0.2.5) &middot;
**[Manual (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[Código de conducta](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## Para titulares de derechos

Si representas a Eugen Systems, o a cualquier otra persona cuyos derechos creas que afecta este proyecto, escribe a
sneadtristen6@gmail.com con el asunto "Rights holder". Leemos cada mensaje y respondemos en 7 días. Si nos pides cambiar
o quitar algo tuyo, lo haremos.

## Créditos

R.U.S.E. 2.0 lo construyen sneadtristen6 y Claude, con la ayuda y el trabajo de las personas de abajo.

- **sneadtristen6 es la mente detrás de R.U.S.E. 2.0.** Las ideas son suyas, él decide en qué se convierte, y juega cada
  cambio en el juego antes de que salga. **Claude**, la IA de Anthropic, le ayuda a convertir sus ideas en planes y
  escribe el código. Juntos, desde septiembre de 2026, han construido RUSE Depot, el modo Conquista, la importación de
  modelos 3D, Map Paint, los mapas nuevos, el editor de mapas, las unidades, RUSE Guard, la comprobación de copias
  propias, Bug Watch y las dos aplicaciones en once idiomas.
- **DomesticNukes:** RUSE Guard fue idea suya, y el nombre es suyo; buena parte de las pruebas más duras; las bases del
  editor de mapas; y los 36 mods de la comunidad de nuestra lista de mods compatibles son suyos.
- **Los autores de los modelos de las unidades de otras épocas**, bajo CC0 o CC BY, cada uno nombrado en el Studio, en
  los créditos de los mods y en la [versión de las unidades de época](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units).
- **(Anonyme) Oozaru:** pruebas y depuración de las primeras aplicaciones con su propia campaña.
- Gracias también a todos los que han probado las aplicaciones, enviado capturas e informado de errores. Los nombres de
  quienes apoyan (primero Monumental Supporters, luego Above & Beyond Supporters) se añaden aquí cuando eligen un nombre público.

## ¿Preguntas? Pregunta a cualquier IA

Todo aquí está escrito con palabras sencillas, así que cualquier asistente de IA (ChatGPT, Claude, Gemini...) puede
responder a partir de ello. Dale el enlace a **[ai/START-HERE.md](ai/START-HERE.md)** o a esta página. ¿Sigues atascado?
Abre una [incidencia](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues).

## Aviso legal

- R.U.S.E. es un juego desarrollado y publicado por Eugen Systems. R.U.S.E. 2.0 es un proyecto gratuito de fans, no
  hecho, aprobado ni respaldado por Eugen Systems, y sin relación con Ubisoft (la editora del juego hasta 2015) ni con
  Valve. Steam es una marca de Valve Corporation.
- Nuestras aplicaciones no incluyen archivos del juego y solo funcionan con una copia que poseas.
- Jugar en línea con una copia con mods, sobre todo una construida con trampas o herramientas de prueba, es bajo tu propio riesgo.
- Términos de uso y privacidad: [PRIVACY.spa.md](PRIVACY.spa.md). Partes de terceros y sus licencias:
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licencia

RUSE Studio y RUSE Launcher son gratuitos con su propia licencia, la R.U.S.E. 2.0 Apps Licence
([LICENSE](LICENSE), en inglés): copyright (C) 2026 sneadtristen6, todos los derechos reservados. Puedes descargar y
usar las aplicaciones, y crear, usar y compartir mods, mapas y complementos hechos con ellas; lo que creas es tuyo. No
puedes copiar, volver a subir, modificar, desmontar ni reutilizar las aplicaciones o su código, ni venderlas, salvo que
sneadtristen6 lo permita por escrito. Las obras de otros que vienen con las aplicaciones conservan sus propias licencias.
El texto en inglés de la licencia es el que cuenta.
