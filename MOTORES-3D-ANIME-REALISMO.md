# Ampliación: realismo, anime y animación 3D

## Repositorios localizados en búsqueda
- [Babylon.js](https://github.com/BabylonJS/Babylon.js): motor web 3D, WebGL/WebGPU, materiales y animaciones.
- [MToon](https://github.com/Santarh/MToon): sombreado anime para Unity.
- [Godot VRM](https://github.com/AzPepoze/godot-vrm): avatares anime, cabello y ropa con física, Godot 4.3+.
- [V-Sekai Godot VRM](https://github.com/V-Sekai/godot-vrm): alternativa VRM/MToon.
- [three-liltoon](https://github.com/mochiya-labs/three-liltoon): materiales anime para Three.js; alfa.
- [Babylon VRM](https://github.com/h-yanagawa/babylon-vrm): expresiones, huesos y avatares.
- [Babylon MMD](https://github.com/noname0310/babylon-mmd): animación de personajes MMD, IK y física.
- [Reze Engine](https://github.com/AmyangXYZ/reze-engine): renderizado anime WebGPU; comprobar soporte móvil.
- [Three Anime Style](https://github.com/xymeow/three-anime-style): sombras anime, contornos y fondos pictóricos.
- [AnimeRenderPipeline](https://github.com/AtyachariOP/AnimeRenderPipeline): experimental; no asumir que su hoja de ruta está implementada.
- [v3d-core](https://github.com/phantom-software-AZ/v3d-core): personajes VRM y renderizado pseudo-2D; comprobar mantenimiento.

## Candidatos adicionales conocidos (verificación individual pendiente)
### Motores y renderizado realista
- [Filament](https://github.com/google/filament): PBR, iluminación física y Android nativo.
- [PlayCanvas](https://github.com/playcanvas/engine): motor web 3D.
- [Bevy](https://github.com/bevyengine/bevy): motor Rust.
- [O3DE](https://github.com/o3de/o3de): motor 3D avanzado.
- [Wicked Engine](https://github.com/turanszkij/WickedEngine): renderizado avanzado.
- [Stride](https://github.com/stride3d/stride): motor C#.
- [libGDX](https://github.com/libgdx/libgdx): juegos Java multiplataforma.
- [raylib](https://github.com/raysan5/raylib): gráficos 2D/3D ligeros.
- [bgfx](https://github.com/bkaradzic/bgfx): abstracción gráfica.
- [Diligent Engine](https://github.com/DiligentGraphics/DiligentEngine): renderizado multiplataforma.
- [Panda3D](https://github.com/panda3d/panda3d): motor Python/C++.
- [jMonkeyEngine](https://github.com/jMonkeyEngine/jmonkeyengine): motor Java 3D.
- [Cocos Engine](https://github.com/cocos/cocos-engine): juegos móviles 2D/3D.
- [OGRE](https://github.com/OGRECave/ogre-next): renderizado 3D.
### Anime, personajes y animación
- [three-vrm](https://github.com/pixiv/three-vrm): avatares VRM web.
- [UniVRM](https://github.com/vrm-c/UniVRM): VRM en Unity.
- [lilToon](https://github.com/lilxyzw/lilToon): materiales anime Unity.
- [Unity Toon Shader](https://github.com/Unity-Technologies/com.unity.toonshader): sombreado estilizado.
- [ozz-animation](https://github.com/guillaumeblanc/ozz-animation): animación esquelética.
- [MediaPipe](https://github.com/google-ai-edge/mediapipe): seguimiento corporal y facial.
- [FreeMoCap](https://github.com/freemocap/freemocap): captura de movimiento.
- [Rigify](https://github.com/blender/blender-addons): referencia de rigging Blender; comprobar versión y distribución actual.
- [MakeHuman](https://github.com/makehumancommunity/makehuman): modelos humanos.
- [Spine runtimes](https://github.com/EsotericSoftware/spine-runtimes): animación 2D esquelética; licencia comercial específica.
- [DragonBonesJS](https://github.com/DragonBones/DragonBonesJS): animación 2D esquelética; comprobar mantenimiento.
### Física, escenarios, efectos y optimización
- [Jolt Physics](https://github.com/jrouwe/JoltPhysics): físicas 3D.
- [Bullet](https://github.com/bulletphysics/bullet3): físicas.
- [PhysX](https://github.com/NVIDIA-Omniverse/PhysX): físicas avanzadas.
- [FastNoise Lite](https://github.com/Auburn/FastNoiseLite): terrenos, nubes y ruido procedural.
- [Godot Terrain3D](https://github.com/TokisanGames/Terrain3D): terrenos.
- [meshoptimizer](https://github.com/zeux/meshoptimizer): optimización de mallas.
- [Basis Universal](https://github.com/BinomialLLC/basis_universal): compresión de texturas.
- [KTX Software](https://github.com/KhronosGroup/KTX-Software): texturas GPU.
- [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD): intercambio de escenas.
- [OpenImageDenoise](https://github.com/RenderKit/oidn): reducción de ruido en renders.
- [OpenColorIO](https://github.com/AcademySoftwareFoundation/OpenColorIO): gestión de color.
- [BlenderProc](https://github.com/DLR-RM/BlenderProc): generación procedural de renders offline.

## Aplicación
Pepito Cartas: Filament si Android nativo compatible, o Babylon/Three.js si web; cartas y mesas PBR, personajes VRM anime opcionales, animaciones esqueléticas y efectos.
SKYBOUND: elegir motor según código existente; terrenos, clima, animación y físicas sin alterar jugabilidad.
Millonario Live: escenarios de concurso, iluminación y avatares animados sin cambiar reglas.
No mezclar motores innecesariamente. Validar licencias, mantenimiento, versiones, GPU, tamaño y rendimiento antes de integrar. Los modelos, movimientos y texturas tienen licencias propias. No se han instalado ni probado estas herramientas.
