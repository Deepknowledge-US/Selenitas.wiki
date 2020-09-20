# Colección de cambios pendientes (siempre sobre la versión master)

## Entorno de programación
  - [x] Arreglar los problemas de tamaño de la ventana gráfica global. **Reabierto**. Sigue dando problemas: hacer que la ventana de Selenitas sea modificable, maximizable, minimizable, etc... Usar funciones del OS para reconocer el tamaño máximo disponible y no pasarse. Más adelante debería mantenerse algo en el fichero de configuración sobre preferencias del usuario y de esa forma adaptarse a la última elección hecha.
  - [x] Cuando un fichero se recarga, no debería reactualizarse todo... al menos, posición y tamaño de la ventana ppal deberían mantenerse.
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
  - [x] Cambiar el comportamiento de movimiento de la cámara (invertir). **Reabierto**. Ajustar la velocidad de cambio al lugar de pulsación (el punto donde se pincha es el que se desplaza exactamente). 
  - [x] Ajustar la velocidad del zoom para que sea utilizable. Poner los valores de zoom como ajustables por configuración de la herramienta. **(Necesita aclaración)**.
  - [x] Eliminar toda la parte de configuración de los ficheros de modelos (inicial y final), y dejar únicamente lo que sea imprescindible. Lo que se hace es cargar un modelo de configuración estándar común a todos los modelos. Un usuario avanzado puede copiar ese fichero de configuración a la carpeta del modelo y adaptarlo a sus necesidades. En ese caso, se leerá el fichero local en vez del global. **Reabierto**, sigue habiendo rastros importantes de una configuración que no tiene porqué manejar el usuario en cada modelo. Importante: Eliminar los `require` inciales comunes y el `setup/start` finales del código.
  - [ ] Eliminar las opciones `ticks`, `xsize`, `ysize` de la configuración. No tienen sentido ni para el modelo ni para el motor gráfico.
  - [x] Usar sistema de referencia matemático habitual: **Reabierto**. Sigue sin funcionar bien.
    1. Eje X positivo hacia la derecha.
    1. Eje Y positivo hacia arriba.
    1. Rotación en radianes: `(cos 0, sin 0) = (1,0)`, `(cos π/2, sin π/2) = (0,1)`, `(cos π, sin π) = (-1,0)`, ...
  - [ ] Hacer que los recursos de los modelos (`shapes`,...) sean independientes del motor... pensar cómo.
  - [ ] Añadir una barra de herramientas bajo el menú con:
    - [ ] Sección de "Simulación" (como un reproductor): &#9198; (setup) , &#9199; (play/stop) , &#10144; (step), &#9203;(ticks), &#128065;(view/not view)
    - [ ] Sección de Ficheros (aunque siga en el menú): &#128459; (New), &#128194; (Open), &#128190; (Save), &#8634; (Reload), &#128221; (edit)
  - [ ] Añadir un menú de "Simulación" (aunque se repita en la barra de herramientas) donde esté "Run/Stop", "Reset/Setup", "Reload",... y con atajos de teclado.
  - [x] Puedes cambiar un fichero mientras tienes abierto Selenitas, pero si lo cierras y vuelves a abrirlo, te ha machacado los cambios (por ejemplo, si cometes un error y Selenitas se cierra). **(Arreglo automático cuando se haga cambio en carga de ejemplos)**.
  - [x] Cambiar "Time between steps" por "\Delta T" (y pensar si se hace más pequeño).
  - [ ] Añadir "ticks" como variable global, y mostrarlo en la barra de herramientas.
  - [ ] A veces hay que pulsar 2 veces un botón para que haga algo.
  - [x] Adaptar todo para que el background sea blanco (o al menos un color mucho más claro). Hay que hacer pruebas, pero tiene más sentido para poder hacer simulaciones que después se puedan imprimir fotogramas. **Se puede configurar, evaluar cambiar color por defecto**.
  - [x] Añadir compatibilidad para UTF8.
  - [ ] ¿Cuántos caracteres admite `label` en una línea? Flexibilizar el uso de representación en el modelo.
  - [x] El nombre del modelo cargado debe aparecer en el título de la ventana: "Selenitas: Modelo-name".
  - [ ] Comprobar el uso de los colores... hacen algo raro, al menos, los links.

## Motor/Lenguaje de Programación
  - [x] Cambiar propiedad de agente: `head` -> `heading` (por cierto, ¿porqué es un vector de 2 posiciones?, para el plano es solo un dato numérico). Hacer que el ángulo se restrinja (en `[0, 2pi]`) en las funciones que lo modifiquen. `rt` y `lt` están al revés (suman y restan ángulos en sentido contrario). Y por alguna extraña razón el valor por defecto de `head` (que debe ser `heading`) es `pi/2`.
  - [x] Cambiar `dist_euc_to_agent` a `dist_euc_to`. Unificar las funciones de distancia (tratarla igual si recibe un vector o un agente, como hace `move_to`).
  - [x] Comprobar el comportamiento de `move_to` (modelo *Link_Walking*). Cuando se intenta usar, parece que se enlaza el segundo agente a la posición del primero.
  - [x] Todos los agentes (relacionales, estructurales, móviles) deben crearse por defecto con `visible = true`.
  - [x] Definir `one_of` para listas ... que devuelve al azar un elemento de la lista.
  - [x] ¿Existe `Kill_and_purge`?, en los ejemplos no se usa, sino que se pone una instrucción bajo la otra.
  - [x] Cambiar nombre de `kill_n_purge` por `kill_and_purge`.
  - [x] Añadir función de truncado/redondeo para números (ver *test_pos_head*).
  - [x] Cambiar `n_decimals` por `round`:
```
local function round(x, n)
    n = math.pow(10, n or 0)
    x = x * n
    if x >= 0 then x = math.floor(x + 0.5) else x = math.ceil(x - 0.5) end
    return x / n
end
```
  - [x] Añadir `random-float(a,b)`:
```
local function random_float(a,b)
    return a + (b-a) * math.random();
end
```
  - [x] Hacer que en las llamadas a las colecciones para iterar en los agentes (por ejemplo, `pairs`) no sea necesario poner `Col.agents`, y valga con `Col`.
     *El shuffle y el ordered aceptan como entrada una familia y estos métodos se encargan de comprobar el dato de entrada y acceder al .agents de la familia si es necesario. Si el usuario usa la función pairs, él mismo deberá dar a la función como dato de entrada el .agents de la familia ya que para cambiar eso (pasar directamente la familia) tenemos que cambiar la propia función pairs de Lua.*
  - [x] Experimentar con un nuevo formato de escritura de `ask` (quizás `ask` desaparezca):
    
```
    for agente in ordered(col) do
       ag ....
    end

    for agente in shuffled(col) do
       ag ...
    end


    -- Ya tenemos shuffled y order, pero hay que llamarlas asi:

    for _,agente in ordered(col) do
       agente ....
    end

    for _,agente in shuffled(col) do
       agente ...
    end

    El primer dato es el indice del elemento actual, esto es necesario porque el iterador necesita como primer elemento un índice. Tanto pairs como ipairs funcionan así.
```
  - [x] Controlar que las colecciones vacías no deben fallar al iterar sobre ellas.
  - [x] Controlar que los operadores de colecciones no fallen al devolver una colección vacía.
  - [ ] *Nuevo*. Cambiar nombre de función global `RUN` por `STEP` (representa mejor el propósito de la función).
  - [ ] La forma de inicializar los agentes con cosas como `self.visible    = obj.visible or true` funciona bien cuando no son valores booleanos, pero impide dar el valor `false` en el inicio.
  - [ ] Dejar `:add` para añadir a colecciones, y escribir `:new` para crear un elemento de una familia. La función `:new` debería devolver el agente recién creado para poder ser usado inmediatamente. La función `Create_n` debería devolver también una colección temporal con los agentes recién creados, para poder ser usados inmediatamente.

## Ambos
  - [ ] Añadir instrucciones para manejar propiedades visuales desde el lenguaje: Se crea una clase nueva llamada `observer` que tiene posición (dónde mira) y zoom, y se actualizan con el ratón, o se pueden actualizar por programación.
  - [ ] Aunque no haya simulación en curso, el sistema está continuamente trabajando... no sé si es problema de cómo está programado que Löve gestione la ejecución.
  - [x] Controlar los errores en Selenitas, no puede cerrarse la aplicación si el usuario comete un error de programación.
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