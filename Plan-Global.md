Selenitas es un motor de simulación multiagente basado en Lua que está compuesto por dos núcleos principales:

1. **Motor Ejecución**: contiene las herramientas necesarias para la definición y ejecución de modelos de simulación en la plataforma. Se debe tener en cuenta que Lua es el  verdadero motor de programación y ejecución de la plataforma. El motor propio de Selenitas está formado a su vez por:
   
   1. **Selelang**: Basado en Lua por medio de extensiones del lenguaje que facilitan la definición de modelos de simulación multiagente. Si intención es ser lo más cercano posible a Lua estándar para que pueda ser ejecutado por cualquiera de sus versiones (incluido LuaJit). Incluye también instrucciones para la definición de la interfaz de uso.
   2. **SelSel**: Contiene implementaciones experimentales para ejecución paralela de algunas instrucciones del lenguaje. En la actualidad se exploran dos líneas de paralelismo: basadas en multihilo para sacar potencia a los procesadores multinúcleo de última generación, y basadas en GPU para aprovechar la potencia que proporcionan las tarjetas gráficas.
   3. **ExperiSel**: Módulo encargado de la definición y ejecución de experimentos masivos sobre medio de modelos de Selenitas.
   4. **Debug**: Herramientas de representación no gráfica de los estados y ejecuciones de modelos y experimentos.
   5. **TopoSel**: Se encarga de la inmersión de la simulación multiagente en un espacio geométrico y topológico específico. En la actualidad, el lenguaje está basado en una inmersión en un espacio $\Re^n$ (normalmente, $n=2$).
   6. **Shuttle**: Encargado de la entrada/salida de datos durante la configuración y ejecución de los modelos y experimentos.
   7. **Verne**: Un sistema de wizards que facilitan la creación de modelos usando plantillas adecuadas que intentan cubrir los casos más habituales.
   8. **Llogo**:
   
2. **Motor Visual**: Permite la visualización gráfica de la ejecución de los modelos de Selenitas en tiempo real. No tiene porqué ser único. En la actualidad el motor que está siendo desarrollado está siendo diseñado usando Löve como motor gráfico subyacente. Consta principalmente de los siguientes módulos:
   
   1. **Corporea**: Es el módulo encargado de la representación gráfica del modelo en un instante cualquier.
   2. **ReactSel**: Es el módulo de programación reactiva (actualmente se usa Löve como motor reactivo) que permite interactuar con el modelo y se encarga de llevar a cabo los procesos de simulación y experimentación.
   3. **InterSel**: Se encarga de gestionar la visualización de las interfaces específicas que el modelador ha creado para cada modelo de la plataforma.
   4. **SelePlot**: Encargado de la generación de plots y representaciones visuales que se pueden usar en las simulaciones de los modelos. Pensar en la opción de diseñar un comunicador con GNUPlot para esta labor.
   
   Siguiendo el formato habitual MVC (Modelo Vista Controlador), entre ambos motores hay una serie de módulos que permiten comunicarse adecuadamente (a modo de controlador).