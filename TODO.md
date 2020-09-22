# Colección de cambios pendientes (siempre sobre la versión master)

## Entorno de programación
  - [ ] Respecto a las ventanas internas de parámetros e interfaz:
    - Cambiar todo lo relacionado con parámetros internos a una librería/clase llamada 'interface'.

        `interface:create_window(name,...)` : Crea una ventana nueva de parámetros/plots/etc

        `window_name:create_slider(name,min,max,inc,value)`: crea un slider en ventana window_name

        `interface:update_values` : actualiza los valores de todos los parámetros (para ponerlo en el `run` si se necesita)

        `interface.name` para acceder al valor de un parámetro dado por un widget del interfaz

    - Para representar los widgets, mantener el orden de creación del código.
    - Arreglar el problema de los slider con valores enteros. El original de Slab parece que lo hace. Si hace falta, añadir una opción para indicar si es de tipo entero o no.
    - Añadir más tipos de widgets, y enriquecer las opciones (tooltip, etiqueta distinta a la variable, etc.)
    - Añadir botón de minimizar ventanas de parámetros
    - Añadir opción de mover ventanas de parámetros
    - Añadir menú con nombres de ventanas de parámetros existentes (ahora hay algo parecido con una sola ventana).

  - [ ] Descargar por defecto una carpeta de ejemplos y no añadirlas al compilado. Permitir que se puedan refrescar los ejemplos descargando un ZIP independiente (a nivel de Github, hacerlo sencillo). El proceso del usuario será:
    1. Descargar Selenitas ejecutable.
    1. Descargar carpeta de ejemplos (que más adelante podrán llevar un tutorial o lo que sea).
    1. En Selenitas se puede configurar la carpeta raíz en que, por defecto, comenzará la búsqueda de modelos.
  - [ ] Eliminar las opciones `ticks`, `xsize`, `ysize` de la configuración. No tienen sentido ni para el modelo ni para el motor gráfico.
  - [ ] Hacer que los recursos de los modelos (`shapes`,...) sean independientes del motor... pensar cómo.
  - [ ] Añadir una barra de herramientas bajo el menú con:
    - [ ] Sección de "Simulación" (como un reproductor): &#9198; (setup) , &#9199; (play/stop) , &#10144; (step), &#9203;(ticks), &#128065;(view/not view)
    - [ ] Sección de Ficheros (aunque siga en el menú): &#128459; (New), &#128194; (Open), &#128190; (Save), &#8634; (Reload), &#128221; (edit)
  - [ ] Añadir un menú de "Simulación" (aunque se repita en la barra de herramientas) donde esté "Run/Stop", "Reset/Setup", "Reload",... y con atajos de teclado.
  - [ ] *Nuevo*. Usar filepicker nativo (https://github.com/Alloyed/nativefiledialog/tree/master/lua)
  - [ ] Añadir "ticks" como variable global, y mostrarlo en la barra de herramientas.
  - [ ] A veces hay que pulsar 2 veces un botón para que haga algo.
  - [ ] Añadir compatibilidad para UTF8. **Reabierto** ¿Un problema de fuentes?
  - [ ] ¿Cuántos caracteres admite `label` en una línea? Flexibilizar el uso de representación en el modelo.
  - [ ] Comprobar el uso de los colores... hacen algo raro, al menos, los links.

## Motor/Lenguaje de Programación
  - [ ] *Nuevo*. Cambiar nombre de función global `RUN` por `STEP` (representa mejor el propósito de la función). **discutir en reunión**
  - [x] La forma de inicializar los agentes con cosas como `self.visible    = obj.visible or true` funciona bien cuando no son valores booleanos, pero impide dar el valor `false` en el inicio.
  - [x] Dejar `:add` para añadir a colecciones, y escribir `:new` para crear un elemento de una familia. La función `:new` debería devolver el agente recién creado para poder ser usado inmediatamente. La función `Create_n` debería devolver también una colección temporal con los agentes recién creados, para poder ser usados inmediatamente.
__La función new ahora devuelve al agente creado. Lo del create_n lo dejo en pausa hasta asegurarnos de si lo necesitamos (ya que esto duplicaría el espacio necesario en memoria para crear una familia).__

## Ambos
  - [ ] Añadir instrucciones para manejar propiedades visuales desde el lenguaje: Se crea una clase nueva llamada `observer` que tiene posición (dónde mira) y zoom, y se actualizan con el ratón, o se pueden actualizar por programación.
  - [ ] Aunque no haya simulación en curso, el sistema está continuamente trabajando... no sé si es problema de cómo está programado que Löve gestione la ejecución.
  - [ ] Crear función `stop_run` que pare la ejecución del modelo. Se ejecuta desde el modelo, pero afecta al comportamiento de Löve. En general, el cambio `Config.go = false que hay actualmente no para la ejecución (parece un problema de cómo está programado el ciclo en Love). En todo caso, debería ser una instrucción propia del lenguaje, que es mucho más intuitivo de usar (y que tendrá como consecuencia que además, se modifique la condición del botón de ejecución).
  - [ ] Añadir funciones:
    - `stop_simulation` que para la ejecución (ha de modificar el botón de la barra de herramientas).
    - `run_simulation` que comience la simulación (ha de modificar el botón de la barra de herramientas).
    - `step_simulation` que ejecuta un solo paso de simulación.
    - `setup_simulation` o `reset_simulation` que borra todo y reinicia el modelo según la función SETUP. 
  - [ ] Añadir ejemplos de agentes estructurales: grid, grid-toro, grafo, etc...

## Simulación acelerada
- [ ] Acelerar partes del motor desde Lua para CPUs multinúcleo
- [ ] Seleccionar una tecnología para computación paralela con GPUs que sirva para AMD y NVIDIA: HIP, SYCL, OpenCL, Vulkan+VUDA+OpenCL...
- [ ] Acelerar la operación de diffuse con CPUs multinúcleo y con GPUs
- [ ] Hacer una selección de funciones "acelerables" en GPUs que pueda ser suficiente para la mayoría de modelos.