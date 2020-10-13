# Colección de cambios pendientes (sobre la versión master)

## Antonio
  - [x] **Prioritario**: Ajustar el sistema de coordenadas: 
    - Los agentes de tamaño 1, no ocupan 1 unidad. Se debe corresponder de manera uniforme el shape con el tamaño que se representa en el mundo. Habíamos hablado de fijar a 128x128px el tamaño estándar de un shape, y si scale=1 entonces esa forma ha de ocupar exactamente un cuadrado de 1x1 unidades del mundo (independientemente del zoom realizado). Eso se lo diremos al usuario, de forma que si la imagen que adjunta ocupa, por ejemplo, 64x64, entonces a scale = 1 ocupará la cuarta parte de la superficie (la mitad en cada dirección), y si añade una imagen de 256x256, entonces ocupara 4 unidades (2 en cada dirección).
    - Actualmente, la separación del grid es de 4 unidades... algo más que raro. Las líneas del grid deben estar separadas entre sí una distancia de 10^k unidades. Dependiendo del zoom, se mostrarán a una escala u otra. Habrá que comprobar qué densidad es la adecuada para cambiar de escala en el grid. 
    - Hacer que el color de los ejes (lo he atenuado respecto a como estaba) se tome de una tabla de valores predeterminados que se pueda modificar. En este caso, son 3 valores: Eje X=0, Eje Y=0, y Eje Normal. En todos ellos debe estar atenuado, porque lo principal es que se vea la simulación.

  - [ ] *Nuevo*. Usar filepicker nativo (https://github.com/Alloyed/nativefiledialog/tree/master/lua)
  - [ ] Hacer que los recursos de los modelos (`shapes`,...) sean independientes del motor. Las añade a la carpeta del modelo (o dentro de ella en una subcarpeta) y las referencia como un fichero (el path relativo) en la variable `shape`. El motor gráfico debe cachear todas las imágenes referenciadas y entonces trabajar con cada una de ellas para el agente correspondiente.
  - [ ] *No sé si está resuelto*. Comprobar el uso de los colores... hacen algo raro, al menos, los links.
  - [ ] Documentar el código de la parte visual.

## Enrique
  - [x] **Prioritario**: Añadir número total de cada tipo de agente en el status_bar. También añadir el zoom actual (valor de 10^k) y las coordenadas del observador (centro de la pantalla, en sustitución de las coordenadas del ratón). __Actualmente muestra el valor de zoom en un intervalo (0, +inf), hay que adaptarlo para que a partir de dicho valor muestre el tamaño del lado usado para las "celdas" del grid__
  - [x] **Prioritario**: Crear lista de instrucciones actuales que puede usar el modelador (a partir de ella yo generaré un pequeño diccionario de uso y ejemplos)
  - [x] Clase Interface: Añadir clase ventana (nombre, posición, tamaño,...) y añadir funciones para crear los widgets dentro. Valorar muy en serio la propuesta de MA de ofrecer una primera ventana por defecto, todo depende de lo complicado que pueda resultar crear una (aunque si su construcción es una sola declaración, no sé si ganamos mucho). Añadir detalles cuando pase a ser prioritario.

## Fernando
  - [ ] Añadir ejemplos de agentes estructurales: grid, grid-toro, grafo, etc...
  - [ ] **Prioritatio**: Preparar ejemplos.
  - [ ] **Prioritatio**: Preparar tutorial/diccionario de funciones con ejemplos.

## Otros
  - [ ] ¿Cuántos caracteres admite `label` en una línea? Flexibilizar el uso de representación en el modelo.
  - [ ] Añadir compatibilidad para UTF8. **Reabierto** ¿Un problema de fuentes?


## Simulación acelerada: Antonio y MA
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