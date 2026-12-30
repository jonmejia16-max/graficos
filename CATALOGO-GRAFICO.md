# Pepito Visual Toolkit

Biblioteca gráfica reutilizable para Pepito Cartas, SKYBOUND, Millonario Live, Tetris, Tutifruti y futuros juegos.

## Motores y renderizado
- [Blender](https://github.com/blender/blender): modelos, cartas, mesas, trofeos y renderizado offline.
- [Three.js](https://github.com/mrdoob/three.js): escenas 3D web.
- [Godot](https://github.com/godotengine/godot): motor de juegos.
- [PixiJS](https://github.com/pixijs/pixijs): renderizado 2D.
- [React Three Fiber](https://github.com/pmndrs/react-three-fiber) y [Drei](https://github.com/pmndrs/drei): escenas React 3D.
- [Rapier](https://github.com/dimforge/rapier): físicas.
- [Postprocessing](https://github.com/pmndrs/postprocessing): efectos cinematográficos.
- [Pixi Open Games](https://github.com/pixijs/open-games): ejemplos.

## Materiales y recursos
- [Material Maker](https://github.com/RodZill4/material-maker)
- [MaterialX](https://github.com/AcademySoftwareFoundation/MaterialX)
- [Poly Haven](https://polyhaven.com/) / [GitHub](https://github.com/Poly-Haven)
- [ambientCG](https://ambientcg.com/)
- [Kenney](https://kenney.nl/assets)
- [SVG Cards](https://github.com/htdebeer/SVG-cards): candidato para naipes tradicionales.
- [Public Domain and CC0 Playing Cards (antes OpenDecks)](https://github.com/AustinGabriel/Public-Domain-and-CC0-Playing-Cards): baraja francesa de 54 cartas en SVG y PNG; CC0 declarada por el repositorio.
- [Block52 Cards](https://github.com/block52/cards): naipes SVG y fichas; licencia MIT indicada en su README.
- [React TTRPG Cards](https://github.com/strangeworlder/react-ttrpg-cards): reparto animado de cartas 3D con físicas Rapier para React; licencia MIT declarada. Evaluar rendimiento antes de integrar en móvil.

## Animaciones y efectos
- [Three Quarks](https://github.com/Alchemist0823/three.quarks)
- [tsParticles](https://github.com/tsparticles/tsparticles)
- [GSAP](https://github.com/greensock/GSAP)
- [Anime.js](https://github.com/juliangarnier/anime)
- [Canvas Confetti](https://github.com/catdad/canvas-confetti)
- [Pixi Filters](https://github.com/pixijs/filters)
- [Effekseer](https://github.com/effekseer/Effekseer)
- [Rive](https://github.com/rive-app)
- [Lottie Android](https://github.com/airbnb/lottie-android)

- [Motion Canvas](https://github.com/motion-canvas/motion-canvas): intros y animaciones explicativas.
- [gifenc](https://github.com/mattdesl/gifenc): exportación GIF.
- [Motion](https://github.com/motiondivision/motion): transiciones y microinteracciones web.
- [TweenJS](https://github.com/CreateJS/TweenJS): interpolación de cartas y objetos.
- [Remotion](https://github.com/remotion-dev/remotion): producción de video programática; revisar condiciones de licencia.
- [Two.js](https://github.com/jonobr1/two.js): gráficos vectoriales 2D.
- [Lottie Web](https://github.com/airbnb/lottie-web): animaciones vectoriales web.
- [Ola](https://github.com/franciscop/ola): interpolación suave.
- [Manim](https://github.com/ManimCommunity/manim): animaciones educativas.
- [Konva](https://github.com/konvajs/konva): lienzos interactivos 2D.
- [Shifty](https://github.com/jeremyckahn/shifty): interpolación y animación.
- [Lume](https://github.com/lume/lume): interfaces web 3D.
- [Recordmee](https://recordmee.com): servicio de grabación y demostraciones; gratuidad y disponibilidad pendientes de comprobar.

Nota: referencias candidatas del 30-12-2026; enlaces abreviados reconstruidos según nombres probables, pendientes de validación. Blender ya figura en motores; no duplicar.

## Avatares e iconos
- [DiceBear](https://github.com/dicebear/dicebear)
- [Game Icons](https://github.com/game-icons/icons)
- [Iconify](https://github.com/iconify/iconify)
- [Kenney Icon Font](https://github.com/nicodinh/kenney-icon-font)
- [OpenMoji](https://github.com/hfg-gmuend/openmoji)
- [Twemoji](https://github.com/jdecked/twemoji)
- [Lucide](https://github.com/lucide-icons/lucide)

## Producción artística y optimización
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- [Fooocus](https://github.com/lllyasviel/Fooocus)
- [Upscayl](https://github.com/upscayl/upscayl)
- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)
- [Rembg](https://github.com/danielgatis/rembg)
- [Pixelorama](https://github.com/Orama-Interactive/Pixelorama)
- [Inkscape](https://gitlab.com/inkscape/inkscape)
- [SVGO](https://github.com/svg/svgo)
- [Sharp](https://github.com/lovell/sharp)
- [glTF Transform](https://github.com/donmccurdy/glTF-Transform)

## Plan para Pepito Cartas
Mesas de madera, cuero y terciopelo con iluminación cálida; cartas vectoriales originales con grosor, sombras y animación de reparto; mascota gato Pepito; avatares expresivos; efectos dorados para caída y limpia; electricidad y partículas para penalizaciones No Mercy; transición de iluminación para Flip; trofeos y botones con volumen. Preparar barajas francesa y española, cartas de colores originales, reversos, portadas, mesas, iconos, avatares y efectos. Priorizar legibilidad y rendimiento móvil.

## Instrucciones para agentes de desarrollo
1. Inspeccionar el motor del proyecto antes de elegir dependencias. No instalar todos los motores.
2. Usar Blender/Material Maker para producir recursos offline; exportar glTF/GLB o imágenes optimizadas según el motor.
3. En proyectos web elegir Three.js para 3D o PixiJS para 2D; añadir efectos y animaciones compatibles. En Android nativo elegir recursos y librerías compatibles con su arquitectura.
4. Consultar documentación oficial de instalación y fijar versiones compatibles. Comprobar licencias de código, modelos, fuentes y recursos individuales; registrar atribuciones y versiones. No copiar marcas ni diseños comerciales de cartas sin autorización.
5. Optimizar SVG, texturas WebP/PNG y modelos; ofrecer niveles gráficos y reducción de movimiento. Probar rendimiento, legibilidad y controles.
6. Mantener lógica de juego independiente de animaciones. No introducir pausas ni modificar mecánicas sin autorización.

## Estado
Catálogo de referencias, no instalaciones ni copias de repositorios. Enlaces, licencias, versiones y compatibilidad pendientes de validación individual. No afirmar que una herramienta está instalada o probada sin evidencia.
