MÓDULO 3D — js/maze3d.js

El módulo usa Three.js desde CDN y extruye los trazados que expone js/maze-data.js.
No hay un segundo laberinto independiente: la fuente geométrica es MAZE.walls, MAZE.left, MAZE.right y MAZE.heartWalls.

Para ampliar el aspecto 3D:
- Cambia la altura de los muros en wallLine(...).
- Ajusta los materiales y colores de los muros.
- Añade modelos GLB/GLTF en assets/3d/ si después se incorporan cofres, puerta o personajes 3D.
- Mantén las coordenadas X/Z de Three.js alineadas con X/Y del mapa 2D.

La vista 3D actual es deliberadamente visual. No pretende permitir colisiones 3D: el juego conserva la lógica de navegación y colisiones 2D para que el trazado de referencia no se altere.
