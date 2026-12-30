# Multijugador y salas QR — 2026-12-30

Cinco referencias nuevas, comprobadas contra los cuatro archivos previos y metadatos públicos GitHub. Licencias del código según GitHub; comprobar dependencias y recursos por separado. No instaladas ni probadas.

| Repositorio | Licencia | Compatibilidad y utilidad | Limitaciones / proyectos |
|---|---|---|---|
| [QuizParty](https://github.com/arvindfroi/quizparty) | MIT | Web estática, WebRTC/PeerJS, PIN y QR, puntuación y editor de preguntas | Señalización pública gratuita sin garantía; NAT puede requerir TURN. Millonario Live, educación. |
| [Joinstick](https://github.com/raprav/joinstick) | MIT | HTML5, Node y WebSocket; teléfonos como mandos, QR, reconexión | Hasta 8 mandos; servidor propio, HTTPS y acceso externo si se juega desde otras casas. Snake, juegos de TV. |
| [Doot](https://github.com/virgilvox/doot-games) | MIT | Web, salas QR, votaciones, minijuegos, editor modular y pantalla compartida | Relay CLASP público o infraestructura propia; persistencia completa requiere servicios adicionales. Tutifruti, Bingo, Millonario Live. |
| [OpenPartyGames](https://github.com/asaf-shitrit/openpartygames) | AGPL-3.0 | Web móvil/TV, salas de 3–8, impostor y dibujo | Cloudflare Workers, Durable Objects y D1 sujetos a cuotas; copyleft de red; packs CC BY-SA 4.0 por defecto. El impostor. |
| [Godot Phone Mass Controllers](https://github.com/splatterfacegames/godot-phone-mass-controllers) | MIT | Godot 4.3+, GDScript, HTTP/WebSocket, QR y reconexión | Acceso remoto opcional mediante túnel Cloudflare; probar exportación y conectividad en TV/Android. SKYBOUND, juegos familiares. |

## Recomendación
Para Millonario Live, evaluar QuizParty como referencia de señalización y salas sin sustituir el juego existente. Para Pepito Cartas, estudiar reconexión y estado autoritativo; no confundir mandos remotos con sincronización completa de partidas. Para juegos familiares con pantalla compartida, Joinstick y el complemento Godot son candidatos. El código abierto no garantiza alojamiento gratuito ilimitado. No ejecutar código externo sin revisión.
