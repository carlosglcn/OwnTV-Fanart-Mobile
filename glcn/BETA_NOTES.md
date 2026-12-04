## Beta

Versión de pruebas de OwnTV Fanart. Se instala al lado de la normal.

- 📝 Acerca de y la bienvenida del primer arranque ya no dicen «reproductor IPTV»: «Tu propio reproductor para Android» / «Tu propio reproductor de TV».

- 🎬 Al retomar una película o un episodio con mpv ya no salta a ExoPlayer tras unos 30 s: la app lo daba por congelado porque mpv empieza en el fotograma clave anterior al punto guardado (unos segundos antes), aunque se estaba viendo bien. Ahora el avance se mide segundo a segundo.

- 🔎 Informe de reproducción: cuando una película parece congelada en mpv, apunta lo que mpv ve en ese momento (reloj, audio, caché, pausa) para encontrar la causa.

- ⏭️ Un episodio que pasa de mpv a ExoPlayer ya no salta solo al siguiente: durante el minuto posterior al cambio, un «final» no se da por bueno. El informe apunta cada final de película o episodio (posición, duración y reproductor).

- ▶️ Un episodio o película ya vista empieza desde el principio. Antes «Continuar» lo abría en su último segundo: mpv se quedaba sin imagen, pasaba a ExoPlayer y este lo daba por terminado al momento.

- 🎞️ Un vídeo que la TV no decodifica por hardware (AV1 en la SHIELD) ya no pasa a ExoPlayer, que solo daba sonido: se queda en mpv. Si mpv arranca sin salida de audio con el passthrough activado, reintenta con el sonido decodificado.

- ⚡ Núcleo: las sincronizaciones largas y la escritura de la guía pueden ceder el paso a la interfaz entre tandas (en el móvil no cambia nada visible).

- ✅ VLC y otros reproductores externos: al volver a la app se guarda dónde te quedaste, y un capítulo o película visto hasta el final (o dejado en los créditos) se marca como visto. Antes en el móvil no se guardaba nada.

- 📺 Seguir viendo: una serie ya no desaparece tras acabar un capítulo si luego empiezas el siguiente y no llega a abrirse.

- 🧾 Informe de reproducción: incluye el mapa del equipo (decodificadores, formatos de audio de la salida, pantalla).

- 🖼️ mpv por software a 10 bits: se pinta según lo que admite la GPU (10 bits reales o conversión a 8 bits), en vez de quedarse en negro.
- 🎞️ Películas y series: si el móvil no tiene ningún decodificador para el vídeo, ExoPlayer lo pasa a mpv en cuanto lee el archivo, en lugar de quedarse con sonido y pantalla en negro.
- 🔍 Canales SD: se abren en mpv con imagen mejorada (desentrelazado, menos bandas y reescalado con RAVU-Lite). La app aprende qué canales son SD la primera vez que los abre.
- 🔍 Canales SD: si un canal resulta ser SD sin decirlo en el nombre, se reabre al momento en mpv con la imagen mejorada (solo esa primera vez; después ya se abre así).
- ✨ Canales SD: limpieza de bloques y ruido, nitidez adaptativa y nivel de mejora según lo que pueda mover el dispositivo; los 720×576 se marcan como 576p.
- 🔄 Incorporado lo último del autor original (OwnTV Mobile 1.1.3 y núcleo 1.0.73): guardar historial por perfil y sección, la tarjeta «Ahora / A continuación» sigue la hora, gestos del reproductor (deslizar de lado para cambiar de canal, qué hace deslizar hacia abajo, brillo/volumen), girar el vídeo con la rotación automática apagada, catch-up por la vía directa y arreglos de Stalker. Deslizar hacia arriba sigue abriendo el cambio rápido de canal.
- ⏭️ Saltar intro: no aparece si la intro dura menos de 10 segundos (series como «Él y ella», con solo un rótulo de unos segundos).
