# Colección de cambios pendientes (sobre la versión master)

## Entorno de programación
  - [ ] Eliminar las opciones `ticks`, `xsize`, `ysize` de la configuración. No tienen sentido ni para el modelo ni para el motor gráfico.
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

  - [ ] Hacer que los recursos de los modelos (`shapes`,...) sean independientes del motor... pensar cómo.
  - [ ] *Nuevo*. Usar filepicker nativo (https://github.com/Alloyed/nativefiledialog/tree/master/lua)
  - [ ] A veces hay que pulsar 2 veces un botón para que haga algo.
  - [ ] Añadir compatibilidad para UTF8. **Reabierto** ¿Un problema de fuentes?
  - [ ] ¿Cuántos caracteres admite `label` en una línea? Flexibilizar el uso de representación en el modelo.
  - [ ] Comprobar el uso de los colores... hacen algo raro, al menos, los links.

## Motor/Lenguaje de Programación
  - [x] *Nuevo*. Cambiar nombre de función global `RUN` por `STEP` (representa mejor el propósito de la función).

## Ambos
  - [ ] ~~Añadir "ticks" como variable global~~, y mostrarlo en la barra de herramientas. _Se ha creado una clase Simulation que contendrá ciertos parámetros de la simulación. Uno de ellos es 'time' que sustituye la variable global 'ticks'_.
  - [ ] Añadir instrucciones para manejar propiedades visuales desde el lenguaje: Se crea una clase nueva llamada `observer` que tiene posición (dónde mira) y zoom, y se actualizan con el ratón, o se pueden actualizar por programación.
  - [ ] Aunque no haya simulación en curso, el sistema está continuamente trabajando... no sé si es problema de cómo está programado que Löve gestione la ejecución.
  - [ ] Crear función `stop_run` que pare la ejecución del modelo. Se ejecuta desde el modelo, pero afecta al comportamiento de Löve. En general, el cambio `Config.go = false que hay actualmente no para la ejecución (parece un problema de cómo está programado el ciclo en Love). En todo caso, debería ser una instrucción propia del lenguaje, que es mucho más intuitivo de usar (y que tendrá como consecuencia que además, se modifique la condición del botón de ejecución).
  - [ ] Añadir funciones:
    - ~~stop_simulation` que para la ejecución (ha de modificar el botón de la barra de herramientas). __¿Esto no sería lo mismo que el stop_run del apartado anterior?__ Sí, en el anterior se habla del problema que se encuentra, pero la solución pasa por quitar lo de config, y se amplía con los comandos de este apartado. Cuando se confirme que la clase config ha desaparecido, se elimina el punto anterior y solo quedaría este.~~ _Una de las funciones de la nueva clase Simulation es la función 'stop' que se encarga de dar un valor de false a su parámetro 'is_running' que es el que se va leyendo desde el motor gráfico para saber si debe pausar la ejecución._
    - ~~`run_simulation` que comience la simulación (ha de modificar el botón de la barra de herramientas).~~ _Esta función se ha implementado en la clase Simulation (al igual que stop). La simulación puede iniciarse con un 'Simulation:start()'_
    - `step_simulation` que ejecuta un solo paso de simulación.
    - ~~`setup_simulation` o `reset_simulation` que borra todo y reinicia el modelo según la función SETUP.~~ _Se ha añadido en la clase Simulation la función 'reset' que reinicia los parámetros de creación de la clase simulation (pone a 0 el contador general de agentes, elimina las familias creadas, etc.)_
  - [ ] Añadir ejemplos de agentes estructurales: grid, grid-toro, grafo, etc...

## Simulación acelerada
- [ ] Acelerar partes del motor desde Lua para CPUs multinúcleo (ver cómo hacer paralelismo básico desde Lua)
- [X] Seleccionar una tecnología para computación paralela con GPUs que sirva para AMD y NVIDIA: HIP, SYCL, OpenCL, Vulkan+VUDA+OpenCL... (empezamos con AMD HIP)
    - Permite compilar código CUDA a HIP, así que podemos desarrollar todo en CUDA
    - Trae portes de librerías de alto nivel de CUDA, como cuRAND, Thrust o CUB, lo cual permitirá hacer código en esas librerías y hacer un porte "sencillo" a AMD: https://rocmdocs.amd.com/en/latest/ROCm_Libraries/ROCm_Libraries.html
    - Problema: la compilación de la plataforma parece dura.
- [ ] Ver cómo usar tablas de Lua desde C sin usar stack (es decir, obtener acceso directo a puntero). Se puede ver cómo se hace en terracuda: https://github.com/willcrichton/terracuda/blob/master/cudalib.t (tiene pinta que no lo hacen así, si no que mantienen una estructura de C y la usan desde Lua).
- [ ] Crear un wrapper de tabla de Lua pero que esté implementada en C. Matamos dos pájaros de un tiro: nos saltamos la restricción de memoria de LuaJIT, y podemos tener una estructura optimizada en C mientras se accede desde Lua (para GPU conviene un struct de arrays en vez de un array de structs).
  - [ ] Ver cómo crear estructuras en C y usarlas desde Lua
  - [ ] Crear una primera estructura en C llamable desde Lua para un solo parámetro (por ejemplo la p de las celdas). Se debe poner una restricción, que el usuario defina un máximo de celdas antes de comenzar la simulación.
  - [ ] Crear una estructura en C para una tabla completa en Lua (por ejemplo, las celdas). Se seguirá imponiendo la restricción de que el usuario indique el máximo de celdas antes de comenzar la simulación.
- [ ] Acelerar la operación de diffuse de las celdas con CPUs multinúcleo (openMP) con llamadas desde C++
- [ ] Acelerar la operación de diffuse de las celdas con GPUs (CUDA a través de HIP) con llamadas desde C++. Ver implementaciones del algoritmo de Jacobi para un kernel eficiente.
- [ ] Hacer una selección de funciones "acelerables" en GPUs que pueda ser suficiente para la mayoría de modelos.
- [ ] Estudiar la defuncionalización para implementar funciones llamables desde la GPU (una aproximación para poder ejecutar funciones en la GPU), como ya se hace en Futhark: http://www.cse.chalmers.se/~myreen/tfp2018/slides/Anders_Kiel_Hovgaard.pdf
- [ ] Añadir ejemplos paralelizados.