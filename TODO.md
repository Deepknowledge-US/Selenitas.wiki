# Colección de cambios pendientes (sobre la versión master)

## Entorno de programación
  - [ ] Arreglar los problemas de tamaño de la ventana gráfica global. **Reabierto**. Sigue dando problemas: hacer que la ventana de Selenitas sea modificable, maximizable, minimizable, etc...
  - [ ] Convertir las ventanas de parámetros en ventanas movibles/minimizables/etc.
  - [ ] Descargar por defecto una carpeta de ejemplos y no añadirlas al compilado. Permitir que se puedan refrescar los ejemplos descargando un ZIP independiente (a nivel de Github, hacerlo sencillo).
  - [ ] Cambiar el comportamiento de movimiento de la cámara (invertir). **Reabierto**. Ajustar la velocidad de cambio al lugar de pulsación, y ajustar la velocidad del zoom para que sea utilizable. Poner los valores de zoom como ajustables por configuración de la herramienta.
  - [ ] Eliminar toda la parte de configuración de los ficheros de modelos (inicial y final), y dejar únicamente lo que sea imprescindible. Lo que se hace es cargar un modelo de configuración estándar común a todos los modelos. Un usuario avanzado puede copiar ese fichero de configuración a la carpeta del modelo y adaptarlo a sus necesidades. En ese caso, se leerá el fichero local en vez del global. **Reabierto**, sigue habiendo rastros importantes de una configuración que no tiene porqué manejar el usuario en cada modelo.
  - [ ] Eliminar las opciones `ticks`, `xsize`, `ysize` de la configuración. No tienen sentido ni para el modelo ni para el motor gráfico.
  - [ ] Usar sistema de referencia matemático habitual: *Reabirto*. Sigue sin funcionar bien.
    1. Eje X positivo hacia la derecha.
    1. Eje Y positivo hacia arriba.
    1. Rotación en radianes: `(cos 0, sin 0) = (1,0)`, `(cos π/2, sin π/2) = (0,1)`, `(cos π, sin π) = (-1,0)`, ...
  - [ ] Hacer que los recursos de los modelos (`shapes`,...) sean independientes del motor... pensar cómo.
  - [ ] Añadir una barra de herramientas bajo el menú con:
    - [ ] Sección de "Simulación" (como un reproductor): &#9198; (setup) , &#9199; (play/stop) , &#10144; (step), &#9203;(ticks)
    - [ ] Sección de Ficheros (aunque siga en el menú): &#128459; (New), &#128194; (Open), &#128190; (Save), &#8634; (Reload), &#128221; (edit)
  - [ ] Añadir un menú de "Simulación" (aunque se repita en la barra de herramientas).

## Motor/Lenguaje de Programación

## Ambos
  - [ ] Añadir instrucciones para manejar propiedades visuales desde el lenguaje.
