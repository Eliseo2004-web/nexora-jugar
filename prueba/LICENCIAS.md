# Licencias de NEXORA

| Qué | Origen | Licencia |
|---|---|---|
| Kael, Lyra, Devorador, Parásito, Evolutivo, Invocador, Sylvagor, coloso, armas, granadas, cofres, adornos de skins, árboles, hongos, cristales, torreta, altar y demás modelos | Hechos para este juego (`generadores/`) | Propios |
| Animaciones, texturas, rostro pintado, iconos y efectos | Hechos para este juego | Propios |
| Efectos de sonido y música (17 pistas) | Compuestos y sintetizados para este juego (`generadores/sonidos.mjs`, `musica.mjs`), sin muestras de terceros | Propios |
| Letra Archivo Black | Google Fonts, The Archivo Black Project Authors | SIL Open Font License 1.1 (uso comercial permitido) |
| Letra Inter | Google Fonts, The Inter Project Authors | SIL Open Font License 1.1 (uso comercial permitido) |
| Voz de la historia (español) | Grabada con ElevenLabs desde `generadores/voces.mjs`; si falta, la voz instalada en el teléfono | El plan Starter (de pago) incluye licencia comercial, también para juegos; lo grabado se puede seguir usando aunque se cancele (elevenlabs.io/pricing y su ayuda, dic. 2026) |
| Nave del battle royale e iconos de monedas | Hechos para este juego (`ovni.gd`, `iconos/t_monedas_*.svg`) | Propios |
| Casas, edificios, torres, puentes, rocas gigantes, criaturas misteriosas, cajas y barriles | Hechos para este juego (`generadores/casas.mjs`, `misterios.mjs`) | Propios |
| Icono e ilustraciones de carga | Dibujados con el propio juego (`pruebas/icono.gd`, `pruebas/portadas.gd`) | Propios |
| Texturas pintadas (piedra, corteza, muros, suelos) | Hechas para este juego (`generadores/texturas.mjs`) | Propias |
| Complemento EffekseerForGodot4 1.80.7 | Effekseer project | MIT (uso comercial permitido; texto en `licencias/effekseer.txt`) |
| 7 efectos de Effekseer (MagicThunder, MagicDark, MagicCold, LightningStrike, Benediction, BloodLance, ToonHit) | Muestras de Effekseer 1.80.8: NextSoft, Pierre, Tktk | CC-0 (dominio público) |
| Física Jolt | Incluida en Godot; Jorrit Rouwe | MIT |
| Motor Godot 4.8 | Godot Engine contributors | MIT (uso comercial permitido) |

Los textos de las licencias de las letras están en `herramientas/fuentes/`.
Las imágenes de referencia que envió el dueño solo sirvieron de inspiración; no se usa ninguna dentro del juego.

- **Malla humana de base**: Human Base Meshes 1.4.1, Blender Studio / Blender Foundation, licencia CC0 (dominio público). https://www.blender.org/download/demo-files/

- **Kael (cabeza y cuerpo, dentro del juego desde 2026-12-30)**: hecho con Meshy, plan gratis, a partir de la imagen del usuario. Licencia CC BY 4.0: en Ajustes → Imagen del juego aparece «Modelo 3D generado con Meshy (meshy.ai), CC BY 4.0» en los créditos.

## Animaciones del cuerpo (2026-12-30)
- **Universal Animation Library** y **Universal Animation Library 2**, versión Standard, de Quaternius. Licencia **CC0 1.0** (uso comercial libre, sin regalías ni crédito obligatorio). Origen: https://opengameart.org/content/universal-animation-library y https://opengameart.org/content/universal-animation-library-2 . Adaptadas al esqueleto de NEXORA con `herramientas/escultura/k_anima.py`.

## Texturas y vegetación del Bosque (2026-12-30)
- `texturas/obra_col.png`, `obra_nor.png` y los modelos `e_bosque`, `ramillete`: obra propia, generados por código (`generadores/texturas_obra.mjs`, `casas.mjs`, `mundo.mjs`). Sin material de terceros.
- `texturas/hojas.png` y los árboles `b_roble`, `b_alto`, `b_ancho`: obra propia, generados por código (`generadores/arboles_bosque.mjs`). Pájaros, mariposas y hojas que caen: obra propia (`mundo.gd`).
- **KayKit Character Animations 1.1** (versión Free), de Kay Lousberg, www.kaylousberg.com. Licencia **CC0 1.0** (uso personal, educativo y comercial; crédito opcional). Solo se usa el movimiento «PickUp». Bajado de la página del autor en itch.io.
