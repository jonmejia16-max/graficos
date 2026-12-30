# Multimedia Android y TV — 2026-12-30

Referencias públicas gratuitas, contrastadas con los seis archivos previos. No instaladas ni probadas. Sin cuotas propias de reproducción local; fuentes externas pueden tener costes y restricciones.

| Repositorio | Licencia declarada | Compatibilidad y utilidad | Limitaciones y proyectos |
|---|---|---|---|
| [VLC Android](https://github.com/videolan/vlc-android) | GPL-2.0 o posterior (aplicación efectiva GPLv3 según README); LibVLC LGPLv2 según README | Android/TV, streaming, codecs, HDR, Chromecast | Verificar licencia exacta de versión y módulos, tamaño y soporte hardware. PepitoTV, PepitoCine, PepitoRadio. |
| [Next Player](https://github.com/anilbeesetti/nextplayer) | GPL-3.0 | Android, Kotlin, Compose, Media3; referencia de reproducción nativa | Copyleft; comprobar compatibilidad TV y control remoto. PepitoCine, Pepito Series. |
| [Sakuro](https://github.com/LinDevHard/sakuro) | GPL-3.0 | Android, Kotlin Multiplatform, Media3/libmpv, shaders Anime4K, HLS/DASH | GPU y tamaño de compilación; licencias separadas de shaders y dependencias; subtítulos online requieren API propia. Pepito Anime. |
| [mpv-android](https://github.com/mpv-android/mpv-android) | MIT para código del repositorio | Android, libmpv; referencia de integración de reproductor | Dependencias nativas tienen licencias independientes; comprobar rendimiento y controles TV. Pepito Anime, PepitoCine. |

Priorizar LibVLC o Media3 según arquitectura existente. Probar decodificación, memoria, mando, reanudación y estabilidad antes de integrar. Usar fuentes multimedia autorizadas; no implica acceso a contenido ni elusión de DRM.
