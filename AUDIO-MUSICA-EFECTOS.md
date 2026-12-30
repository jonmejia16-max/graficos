# Audio, música y efectos — 2026-12-30

Cinco referencias nuevas frente a los cinco archivos previos consultados. Licencias declaradas en las páginas oficiales GitHub. Código abierto sin cuotas propias de ejecución local; no instalado ni probado.

| Repositorio | Licencia | Compatibilidad y utilidad | Limitaciones y proyectos |
|---|---|---|---|
| [Oboe](https://github.com/google/oboe) | Apache-2.0 | Android C++/NDK, audio de baja latencia | Requiere integración nativa y pruebas por dispositivo. Pepito Karaoke, juegos Android/TV. |
| [wavesurfer.js](https://github.com/katspaugh/wavesurfer.js) | BSD-3-Clause | JavaScript/TypeScript web, reproducción y visualización de ondas | Archivos largos pueden consumir memoria; CORS para fuentes remotas. Pepito DJ, editor musical. |
| [howler.js](https://github.com/goldfire/howler.js) | MIT | JavaScript, Web Audio/HTML5, reproducción y efectos de sonido | Restricciones de autoplay y codecs del navegador; no es motor DJ completo. Millonario Live, Pepito Cartas, Snake. |
| [Pedalboard](https://github.com/spotify/pedalboard) | GPL-3.0 | Python, procesamiento de audio, efectos y plugins | Copyleft; comprobar licencias de plugins y distribución. No asumir Android nativo. Pepito DJ, producción offline. |
| [librosa](https://github.com/librosa/librosa) | ISC | Python, análisis musical, tempo y características espectrales | Análisis no garantiza sincronización perfecta; dependencias científicas y coste de CPU. Pepito DJ, karaoke. |

Priorizar howler.js para efectos web, Oboe para audio nativo y librosa para análisis previo de canciones. No requieren API de pago para sus funciones locales. No incluyen derechos sobre música de terceros. Revisar dependencias, versiones y rendimiento antes de integrar. No modificar aplicaciones existentes.
