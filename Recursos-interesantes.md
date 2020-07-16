Junto a los repositorios oficiales de [Lua](http://www.lua.org) y las [distribuciones](http://luadist.org) que ellos indican en su página, tenemos también un IDE completo para Lua llamado [Zerobrane](https://studio.zerobrane.com), aunque también hay plugins para los editores habituales ([Visual Studio Code](https://code.visualstudio.com), por ejemplo).

Los dos repositorios más habituales, y donde hemos de buscar módulos ya en funcionamiento para no reinventar la rueda veces:

* [LuaRocks](https://luarocks.org)
* [Awesome Lua](https://github.com/LewisJEllis/awesome-lua)

A mí me resulta más cómodo mirarlo en este último, porque ofrece cierta categorización de un vistazo. Merece la pena perder un día en ir mirando lo que hay ahí hecho y reusar o basarnos en soluciones ya existentes, pero hay cosas que no están y se pueden encontrar en LuaRocks. Tened en cuenta que algunas librerías pueden aparecer dentro de otras porque son paquetes de utilidades. Y vais a encontrar (por ejemplo para **Enrique**) una parte dedicada a OOP con el par de librerías más completas... pero incluso de OOP hay otras librerías disponibles en LuaRocks.

Hay una distribución que a mí me ha parecido muy interesante (y habría que mirar si trae ya lo que podemos necesitar). Se basa en LuaJIT, algo que puede compensar porque LuaJIT es bastante más rápido en ejecución que Lua (el problema, que no he visto versiones posteriores a Lua5.1):

* [LuaPower](https://luapower.com)

Utilidades varias y códigos de Lua que puede ser interesante tener a mano (quizás estén también en repositorios anteriores, no lo sé):

* http://mirven.github.io/underscore.lua/
* https://github.com/wesleywerner/lua-star
* https://github.com/Tjakka5/Concord
* https://github.com/stetre/moonlibs (**Antonio**)
* https://lua-stdlib.github.io/lua-stdlib/
* https://github.com/airstruck/knife
* https://tieske.github.io/Penlight/index.html (OOP, comparativa: https://github.com/limadm/lua-oo) (**Enrique**)
* https://github.com/lorensi/luafuzzy (Lógica Difusa)
* https://github.com/Yonaba/Algorithm-Implementations (**Pablo**)
* https://github.com/atrilla/aima (implementación de algunos algoritmos del libro AIMA) (**Pablo**)

De grafos: (**Enrique**, para ti)

* http://luagraph.luaforge.net (muy antiguo, pero en el que se basan los demás)
* https://github.com/chen0040/lua-graph (algo más moderno, pero no sé si completo, creo que está basado en el anterior)
* https://github.com/hleuwer/luagraph (creo que es el LuaGraph 2.0)

Nos hará falta también librerías de representación gráfica de funciones, histogramas, etc...

* https://scilua.org (computación científica y algunas otras, por ejemplo, conexión con R)
* http://franko.github.io/graph-toolkit/graphics.html

Cuda (**Antonio**):

* https://github.com/willcrichton/terracuda

Sitios Adicionales relacionados con Lua:

* https://www.geeks3d.com (**Antonio**, mira GeexLab). Por ejemplo, hablan de la conversión de todo a Lua 5.4
* http://www.luxinia.de
* https://love2d.org (Es el motor de videojuegos que os comenté)
* https://github.com/love2d-community/awesome-love2d (Recursos para Löve2D)
* https://lovr.org (una "versión" de Love2D para VR)

Cuando encontremos algo interesante, lo añadimos por este medio, que así queda registrado.