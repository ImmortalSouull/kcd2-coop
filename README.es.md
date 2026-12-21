<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance%20II-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance 2** — cooperativo para **Kingdom Come: Deliverance II**: juega la historia con hasta 4 amigos.

> **Beta (v0.1.26) — puede haber errores.** Explorad Bohemia juntos: hasta 4 jugadores se ven caminar, correr,
> agacharse, montar, luchar (los ataques y bloqueos se replican) y llevar su propia ropa. Los PNJ y animales cercanos
> son compartidos, el botín de cofres y cuerpos puede compartirse, la experiencia se reparte con los amigos cercanos,
> dormir/esperar y el viaje rápido funcionan en grupo, las marcas y la brújula muestran dónde están tus amigos. Las
> misiones secundarias del anfitrión pueden avanzar también en tu partida (nuevo, desactivado hasta que lo actives en
> F7); la historia principal y las partidas guardadas aún no se comparten. Los informes de la beta ayudan mucho: pulsa
> F7 o escribe en la página de Nexus.

## Lo que hará
- Hasta 4 jugadores. Únete con una invitación de Steam, un código corto de sala o la lista pública de salas, también a mitad de partida.
- Juega como una copia de Henry, con tu propio personaje o como un compañero de la historia.
- Toda la historia juntos: elecciones de diálogo por votación, escenas con un temporizador de «esperar a todos».
- Migración de anfitrión: si el anfitrión se va, otro jugador toma el relevo.
- HUD realista: sin barras de vida sobre los amigos, nombres solo de cerca.
- Juego limpio: se comprueban los objetos y el dinero que aparecen de la nada.
- Una ranura de guardado cooperativa aparte: tus partidas de un jugador nunca se tocan.

## Instalación
1. Descarga la última versión y descomprímela en cualquier lugar.
2. Ejecuta `install.bat` (encuentra el juego a través de Steam).
3. Inicia el juego desde Steam como siempre.

Desinstalar: `uninstall.bat`. Tus partidas guardadas no se tocan.

## Cómo jugar (por ahora)
Abre la consola con `~`:
- `coop_host` crea una sesión solo para amigos (`coop_host public` para la lista pública), `coop_invite` abre el diálogo de invitación de Steam.
- `coop_join CÓDIGO` se une con el código que ve el anfitrión.
- `coop_status` · `coop_leave`.

Menú cooperativo: pulsa **F7** (crear, invitar, unirse con código, salir, voz). El menú y los avisos salen en el idioma del juego.
Marca: el **botón central del ratón** marca para todos lo que miras. Los compañeros lejanos aparecen bajo la brújula.
Dormir / esperar (**T** o una cama): el tiempo solo avanza cuando todos confirman; el último en confirmar lo inicia para todos.
Viaje rápido: los compañeros que estaban a tu lado pueden pulsar **F8** en 30 s para seguirte.
Dados: ponte junto a un compañero, **F7** → «Jugar a los dados con ...» (reglas del juego, apuesta opcional).
Carrera: ponte junto a un compañero, **F7** → «Carrera con ...» (a pie o a caballo, hasta un pueblo cercano o un lugar que hayas guardado, apuesta opcional; la meta aparece bajo la brújula).
Hablar con un amigo: acércate a un compañero y pulsa **E** en el aviso «Hablar» del juego: desde la conversación puedes darle dinero o un objeto, jugar a los dados o echar una carrera. Intercambio: "Intercambio con ..." (desde la conversación o en **F7**): ambos ofrecéis objetos y dinero, ambos aceptáis y todo cambia de manos.
Ventajas de equipo: una rama «Camaradería» que solo crece jugando juntos (luchar con un amigo cerca, dados y carreras, levantar a un compañero, tiempo juntos): 8 niveles, una ventaja por cada uno, elegida en **F7** → «Camaradería». Viaje rápido juntos: una regla del anfitrión en **F7** («Viaje rápido: juntos», por votación si hay más jugadores) lleva consigo a todos los que estén a 30 m.
Tiro con arco: en un campo de tiro (el campamento de Zikmund, Bylany cerca de Kutná Hora, ...) ponte junto a un compañero, **F7** → «Tiro con arco con ...» (a pie o a caballo, 5 o 10 flechas, apuesta opcional; puntuación del concurso del juego: 5 el centro, 2 el anillo interior, 1 la diana).
Conversaciones: mientras un jugador habla con un PNJ, los demás lo ven y no pueden iniciar el mismo diálogo.
Respuestas en diálogos: los compañeros a menos de 30 m votan la respuesta (**F7**; quien habla también puede pulsar **1-9**); gana la mayoría. Junto a cada respuesta se ve quién la eligió.
PNJ inconscientes: un PNJ noqueado en la partida de un amigo también queda inconsciente en la tuya y se levanta a la vez; si noqueas a un PNJ junto a un amigo, también cae en su partida.
Misiones secundarias del anfitrión: activa en **F7** "Misiones secundarias del anfitrión" y las misiones secundarias del anfitrión empezarán, avanzarán y terminarán también en tu partida, con los avisos y el diario del juego. Lo que ya has terminado sigue terminado. Tus partidas guardadas siguen siendo tuyas: después no se puede guardar hasta que cargues una partida. Sin la opción, y en la historia principal, ves breves avisos de lo que hace el anfitrión. Cuando una misión da dinero, el anfitrión tiene en **F7** "Parte de la recompensa" y puede dar a cada amigo que esté a su lado una parte igual.
Combates: los golpes de un amigo a un enemigo cuentan en la partida de todos, un enemigo muerto por un jugador cae muerto en el mismo sitio en todas las pantallas, y un cuerpo tiene el mismo botín para todos. Si te derriban: quedas fuera de combate 60 s, los golpes ya no te hieren y un amigo a tu lado puede levantarte (después, 5 s de protección). Los enemigos ahora también van a por tus amigos: en un combate se reparten entre todos los jugadores que siguen en pie, y un combate en la partida de un jugador empieza también en la de los demás. Los enemigos suelen luchar contra el mismo jugador en todas las pantallas, así que están más o menos en el mismo sitio para todos; un enemigo de un campamento aún puede calmarse en una pantalla mientras lucha en otra. Aún no compartido: los golpes sueltos, cada partida muestra los suyos.

Chat: pulsa **Y**, escribe, **Enter** envía, **Esc** cancela.

## Informes de errores
Cuando el mod falla o encuentra un error, envía un informe (traza de la pila, versión del juego y del mod, sin datos
personales) para poder corregirlo. Para desactivarlo, pon esto en `Bin\Win64MasterMasterSteamPGO\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```

## Requisitos
Kingdom Come: Deliverance II en Steam (versión del juego 1.5.6). Todos necesitan la misma versión del mod.
Las versiones antiguas del juego (p. ej. 1.5.0) no son compatibles: actualiza el juego. Si `coop_host` responde que el mod no está activo, falta `dinput8.dll` o la versión del juego no encaja: mira `Bin\Win64MasterMasterSteamPGO\co_deliverance.log`.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de la que lo descargaste, con un enlace) y añadirlo a colecciones de Nexus. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Términos completos: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
