Con el fin de hacer Selenitas mucho más accesible al usuario y suavizar la curva de introducción y aprendizaje, que debe centrarse en el objetivo de modelado con agentes, hemos intentado crear una interfaz que resulte cercana a cualquier usuario de aplicaciones informáticas, con las secciones habituales que se pueden encontrar: Barra de menú (ficheros, edición,ayuda,...), barra de herramientas (accesos directos a las operaciones más habituales), barra de estado (con información genérica en tiempo real del modelo), etc.

Vamos a analizas uno a uno los elementos anteriores, detallando tus componentes:

### Menú Principal

1. **File**:
   1. **New**: Aunque ahora mismo no tiene editor propio, esta opción pide el nombre (con path) del nuevo modelo, y aplica un primer wizard para la generación automática de una plantilla sobre la que trabajar. Además, añade por defecto un fichero `model.md` para escribir información relacionada con el modelo.
   2. **Open**: Abre un modelo nuevo y lo carga en memoria (no ejecuta el `setup`).
   3. **Reload**: Recarga el modelo abierto actualmente (permite modificar el fichero con un editor externo y recargarlo actualizado).
   4. **View File**: Muestra el fichero actual en un visor (no editable).
   5. **Edit (external)**: Usa un editor externo para editar el fichero actual.
   6. **Clone**: Clona el modelo actual en un modelo con nombre nuevo, y lo abre.
   7. **Close**: Cierra el fichero actual.
   8. `-------`: Separador
   9. **Settings**: Accede a las ventanas de configuración de la plataforma (carpeta por defecto de modelos, valores de variables del sistema, etc.).
   10. **Quit**: Sale de Selenitas.
2. **Edit**:
   1. **Mouse Mode**:	
      1. **Perspective**: El ratón se usa para modificar el observador (centro y zoom).
      2. **Info**: El ratón se usa para mostrar información de los agentes sobre los que se hace clic.
      3. **Interaction**: El ratón se usa para interactuar con el modelo.
3. **View**:
   1. **Reset Perspective**: Permite cambiar la posición y zoom del observador a la situación inicial.
   2. **Grid On/Off**: Activa/Desactiva el grid de visualización del mundo.
   3. **Performance**: Muestra una ventana con estadísticas de ejecución del modelo. Es posible que se cambie por un **Performance On/Off** que active o desactive una ventana translucida con esa información.
   4. **Model Info**: Los modelos pueden tener adjunto un fichero `model.md`, en Markdown, que contiene información acerca de cómo se usa el modelo, características interesantes, etc. Posiblemente, visible compilando el fichero para verlo en un navegador.
   5. **Model Windows**: Permite decidir qué ventanas del interfaz del modelo son visibles: `All`, `Windows1`, `Windows2`,...
   6. **Model Families**: Permite decidir qué familias del modelo son visibles (¿los agentes que tengan `visible=false` no serán visibles de ninguna forma?, ¿o se ponen 3 opciones: *visible*, *no visible*, *según modelo*?): `All`, `Family1`, `Family2`,...
   7. **Model Resources**: Conjunto de recursos asociados al modelo: shapes, definición de estructuras, ficheros de datos, definición de experimentos, códigos de utilidades,...
4. **Simulation**:
   1. **Run/Stop**: EJecuta/Para el modelo en modo continuo (puede ser parado por medio de código también).
   2. **Step**: Da un paso de ejecución del modelo actual.
   3. **Reset/Setup**: Ejecuta la función setup del modelo actual (resetea el modelo a su situación inicial y considera los parámetros de configuración según sus valores actuales).
   4. **Update View On/Off**:
5. **Help**:
   1. **Docs**: Documentación del proyecto (por defecto, HTML bajado junto con la aplicación, que debe ser un clon de la doc ofrecida en la web).
   2. **Tutorials**: Sistema creciente de tutoriales para enseñar algunas de las características y métodos que se pueden seguir en Selenitas, desde cosas básicas a más avanzadas (como generación de estructuras).
   3. **Issues**: Página de Github para publicar problemas/propuestas relacionadas con la herramienta-
   4. `-------`
   5. **About**: Acerca de...

Bajo el menú principal podemos encontrar una barra de herramientas que tiene atajos (en forma de iconos) para las acciones más comunes y principales.