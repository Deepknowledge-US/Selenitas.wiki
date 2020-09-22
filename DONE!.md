# Colección de cambios pendientes (siempre sobre la versión master)

## Entorno de programación
  - [x] Arreglar los problemas de tamaño de la ventana gráfica global. **Reabierto**. Sigue dando problemas: hacer que la ventana de Selenitas sea modificable, maximizable, minimizable, etc... Usar funciones del OS para reconocer el tamaño máximo disponible y no pasarse. Más adelante debería mantenerse algo en el fichero de configuración sobre preferencias del usuario y de esa forma adaptarse a la última elección hecha.
  - [x] Cuando un fichero se recarga, no debería reactualizarse todo... al menos, posición y tamaño de la ventana ppal deberían mantenerse.
  - [x] Cambiar el comportamiento de movimiento de la cámara (invertir). **Reabierto**. Ajustar la velocidad de cambio al lugar de pulsación (el punto donde se pincha es el que se desplaza exactamente). 
  - [x] Ajustar la velocidad del zoom para que sea utilizable. Poner los valores de zoom como ajustables por configuración de la herramienta. **(Necesita aclaración)**.
  - [x] Eliminar toda la parte de configuración de los ficheros de modelos (inicial y final), y dejar únicamente lo que sea imprescindible. Lo que se hace es cargar un modelo de configuración estándar común a todos los modelos. Un usuario avanzado puede copiar ese fichero de configuración a la carpeta del modelo y adaptarlo a sus necesidades. En ese caso, se leerá el fichero local en vez del global. **Reabierto**, sigue habiendo rastros importantes de una configuración que no tiene porqué manejar el usuario en cada modelo. Importante: Eliminar los `require` inciales comunes y el `setup/start` finales del código.
  - [x] Usar sistema de referencia matemático habitual: **Reabierto**. Sigue sin funcionar bien.
    1. Eje X positivo hacia la derecha.
    1. Eje Y positivo hacia arriba.
    1. Rotación en radianes: `(cos 0, sin 0) = (1,0)`, `(cos π/2, sin π/2) = (0,1)`, `(cos π, sin π) = (-1,0)`, ...
  - [x] Puedes cambiar un fichero mientras tienes abierto Selenitas, pero si lo cierras y vuelves a abrirlo, te ha machacado los cambios (por ejemplo, si cometes un error y Selenitas se cierra). **(Arreglo automático cuando se haga cambio en carga de ejemplos)**.
  - [x] Cambiar "Time between steps" por "\Delta T" (y pensar si se hace más pequeño).
  - [x] Adaptar todo para que el background sea blanco (o al menos un color mucho más claro). Hay que hacer pruebas, pero tiene más sentido para poder hacer simulaciones que después se puedan imprimir fotogramas. **Se puede configurar, evaluar cambiar color por defecto**.
  - [x] Añadir compatibilidad para UTF8.
  - [x] El nombre del modelo cargado debe aparecer en el título de la ventana: "Selenitas: Modelo-name".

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
  - [x] La forma de inicializar los agentes con cosas como `self.visible    = obj.visible or true` funciona bien cuando no son valores booleanos, pero impide dar el valor `false` en el inicio.
  - [x] Dejar `:add` para añadir a colecciones, y escribir `:new` para crear un elemento de una familia. La función `:new` debería devolver el agente recién creado para poder ser usado inmediatamente. La función `Create_n` debería devolver también una colección temporal con los agentes recién creados, para poder ser usados inmediatamente.
__La función new ahora devuelve al agente creado. Lo del create_n lo dejo en pausa hasta asegurarnos de si lo necesitamos (ya que esto duplicaría el espacio necesario en memoria para crear una familia).__

## Ambos
  - [x] Controlar los errores en Selenitas, no puede cerrarse la aplicación si el usuario comete un error de programación.

## Simulación acelerada
