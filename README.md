# Pelota Vasca

Juego de **pelota mano en trinquete** para navegador. Un solo archivo HTML, sin dependencias ni instalación: ábrelo y juega.

![Menú](docs/menu.jpg)

## Características

- Trinquete con perspectiva: frontis, chapa, galería con rejillas y grada con público que salta cuando marcas y se lamenta cuando marca el rival, y suena una celebración cuando marcas, focos y líneas de cancha.
- **Campeonato** con cuatro rivales de dificultad creciente (Mikel ★, Amaia ★★, Iñaki ★★★ y Markel ★★★★): el primero falla y se coloca mal a menudo, el último apenas falla y reacciona al instante. El progreso se guarda en el navegador.
- **Partido rápido** contra cualquier rival y **dos jugadores** en el mismo teclado (solo en ordenador; en el móvil el botón aparece en gris, usa el modo online).
- **Online con un amigo**, cada uno en su móvil u ordenador, con un código de 4 letras o un enlace.
- Golpeo con tres fuerzas: **suave (dejada)**, **normal** y **fuerte**.
- Efectos: cámara lenta al ganar el tanto, destellos, sacudida de cámara, polvo, marcador animado y sonido procedural con murmullo del público y un pad suave de fondo (sin archivos de audio).

- Pantalla de carga con la pelota rebotando en el frontis.
- **Euskera, castellano e inglés** (botón ES/EUS/ENG; se detecta el idioma del navegador). *Las traducciones al euskera están pendientes de revisión.*
- **Dificultad** fácil / normal / difícil en el partido rápido.
- **Estadísticas** al terminar (golpes, fuertes, dejadas, intercambio más largo y récord).
- **Música y efectos** se activan por separado; en el móvil vibra al golpear y mantiene la pantalla encendida.
- Funciona en ordenador y móvil (joystick y botón táctiles).
- **Tutorial** de 3 pasos la primera vez, **repetición en cámara lenta** de los rallies largos y marca de bote más visible.
- **Modo parejas (2 contra 2)** en partido rápido: tú y Ane contra dos rivales, con reparto de zonas delantero/zaguero.
- **Reto diario**: un reto distinto cada día (igual para todos) con racha de días seguidos.
- **Cortada**: golpea con el joystick abajo y a un lado para que la pelota se abra y se pegue a la pared.
- **Kantari**: canta el tanteo tras cada tanto y avisa del tanto de partido; comentarios en los peloteos largos.
- **Compartir resultado**: al acabar, genera una imagen con el marcador y tus estadísticas para mandarla.
- **Modo entrenamiento**: solo contra el frontis, con racha de golpes y récord.
- **Ajustes**: música, efectos, vibración, idioma, repeticiones, calidad gráfica (modo ahorro a 30 fps), modo zurdo y tamaño de los controles táctiles.
- **Tu pelotari**: elige nombre y color de faja y txapela.
- **Logros y estadísticas**: 14 logros (txapeldun, imbatible, racha de 30…) y totales de partidos, golpes y tantos.
- **Online más robusto**: aviso de conexión inestable, botón Reintentar y compartir enlace.
- **Instalable como app** (PWA, pantalla completa): botón "Instalar como app" en el menú cuando el navegador lo permite, y botón de pantalla completa.

| Partido | Móvil |
|---|---|
| ![Partido](docs/partido.jpg) | ![Móvil](docs/movil.jpg) |

## Cómo se juega

Los dos pelotaris golpean la pelota contra el frontis por turnos.

**Pierdes el tanto si:**

- la pelota bota antes de tocar el frontis;
- toca la parte gris/roja de abajo (chapa) cualquier parte de la franja de arriba, blanca, roja o gris, también en las paredes laterales, o el techo (fuera);
- bota antes de la línea corta;
- no la devuelves antes del segundo bote.

**Saque:** debe botar pasada la segunda línea blanca. Dos faltas son un tanto para el rival. Se juega a 6, 8 o 10 tantos según el rival.

### Controles

| Acción | Jugador 1 (rojo) | Jugador 2 (azul) | Móvil |
|---|---|---|---|
| Moverse y apuntar | `W` `A` `S` `D` | Flechas | Joystick |
| Golpear | `F` (o `Espacio`) | `Enter` | Botón ESKU |
| Pausa | `Esc` o `P` | | Botón de pausa |

En un partido contra la CPU valen tanto WASD como las flechas, y `Espacio`, `F` o `Enter` para golpear.

**Golpear:** mantén pulsado y suelta cuando la pelota llegue a tu mano. La barra sobre tu cabeza marca la fuerza:

- verde: suave, la pelota cae pegada al frontis (dejada);
- amarillo: normal;
- rojo: fuerte, rápida y profunda, pero menos precisa.

**Dirección:** con la dirección pulsada al soltar, izquierda o derecha cruza la pelota, arriba hace un globo y abajo un tiro raso.

## Online

Pulsa **Online con un amigo**. Uno crea la partida y le manda el código (o el enlace) al otro. Quien crea la partida es el rojo y quien entra es el azul. Los controles son los de un solo jugador.

La conexión es directa entre los dos navegadores con [PeerJS](https://peerjs.com/) (WebRTC); el servicio público de PeerJS solo se usa para emparejarlos. El anfitrión ejecuta toda la simulación y el invitado le envía sus controles, así que la partida puede notar algo de retraso según la conexión. Necesita internet y servir el juego desde una página normal, por ejemplo GitHub Pages. Con `?net=bc` en la URL se puede probar entre dos pestañas del mismo navegador sin red.

## Ejecutar

Abre `index.html` en el navegador. Para servirlo en local:

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

También se puede publicar tal cual con GitHub Pages (rama `main`, carpeta raíz).

## Tecnología

HTML, CSS y JavaScript. Sin librerías salvo PeerJS, que se carga solo al usar el modo online. Dibujo con `canvas` 2D y proyección en perspectiva hecha a mano, audio con Web Audio y guardado en `localStorage`. Las fuentes (Playfair Display y Oswald) se cargan desde Google Fonts y, si no están disponibles, se usan fuentes del sistema.

## Licencia

MIT. Consulta [LICENSE](LICENSE).
