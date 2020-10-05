# Colección de cambios pendientes (sobre la versión master)

## Entorno de programación
  - [ ] Arreglar los problemas del sistema coordenado: 
    - Los agentes de tamaño 1, no ocupan 1 unidad
    - Cuando avanzan 1 unidad, no se han desplazado 1 unidad del mundo
    - La separación del grid es de 4 unidades... algo más que raro
    - El grid no se adapta al zoom
    - He cambiado el color de los ejes
  - [ ] Respecto a las ventanas internas de parámetros e interfaz:
    - Cambiar todo lo relacionado con parámetros internos a una librería/clase llamada 'interface'.

        `interface:create_window(name,...)` : Crea una ventana nueva de parámetros/plots/etc

        `window_name:create_slider(name,min,max,inc,value)`: crea un slider en ventana window_name

        `interface:update_values` : actualiza los valores de todos los parámetros (para ponerlo en el `run` si se necesita)

        `interface.name` para acceder al valor de un parámetro dado por un widget del interfaz

    - Para representar los widgets, mantener el orden de creación del código.
    - Añadir más tipos de widgets, y enriquecer las opciones (tooltip, etiqueta distinta a la variable, etc.)

  - [ ] Hacer que los recursos de los modelos (`shapes`,...) sean independientes del motor... pensar cómo.
  - [ ] *Nuevo*. Usar filepicker nativo (https://github.com/Alloyed/nativefiledialog/tree/master/lua)
  - [ ] Añadir compatibilidad para UTF8. **Reabierto** ¿Un problema de fuentes?
  - [ ] ¿Cuántos caracteres admite `label` en una línea? Flexibilizar el uso de representación en el modelo.
  - [ ] Comprobar el uso de los colores... hacen algo raro, al menos, los links.

## Ambos
  - [ ] Añadir funciones:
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