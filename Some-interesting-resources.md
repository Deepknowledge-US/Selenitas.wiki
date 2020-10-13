Along with the official [Lua](http://www.lua.org) repositories and the [distributions](http://luadist.org) they indicate on their page, we also have a complete IDE for Lua called [Zerobrane](https://studio.zerobrane.com), although there are also plugins for the usual editors ([Visual Studio Code](https://code.visualstudio.com), for example).

The two most common repositories, and where we have to look for modules already in operation in order not to reinvent the wheel:

* [LuaRocks](https://luarocks.org)
* [Awesome Lua](https://github.com/LewisJEllis/awesome-lua)
* [Otro Awesome Lua](https://github.com/uhub/awesome-lua)

I find it more comfortable to look at it in the former, because it offers some categorization at a glance. It's worth spending a day looking at what's there and reusing or building on existing solutions, but there are things that are not there and can be found at LuaRocks. Keep in mind that some libraries may appear inside others because they are utility packages. And you will find (for example for **Enrique**) a part dedicated to OOP with the most complete couple of libraries... but even from OOP there are other libraries available in LuaRocks.

There is a distribution that I found very interesting (and we should see if it brings what we might need). It is based on LuaJIT, something that can compensate because LuaJIT is much faster in execution than Lua (the problem, that I have not seen versions later than Lua5.1):

* [LuaPower](https://luapower.com)

Miscellaneous utilities and Lua scripts that may be interesting to have at hand (maybe they are also in previous repositories, I don't know):

* http://mirven.github.io/underscore.lua/
* https://github.com/wesleywerner/lua-star
* https://github.com/Tjakka5/Concord
* https://github.com/stetre/moonlibs (**Antonio**)
* https://lua-stdlib.github.io/lua-stdlib/
* https://github.com/airstruck/knife
* https://tieske.github.io/Penlight/index.html (OOP, comparison: https://github.com/limadm/lua-oo) (**Enrique**)
* https://github.com/lorensi/luafuzzy (Fuzzy Logic)
* https://github.com/Yonaba/Algorithm-Implementations (**Pablo**)
* https://github.com/atrilla/aima (implementation of some algorithms from the AIMA book) (**Pablo**)
* https://github.com/FourierTransformer/ftcsv (Interfaz rápido para CSV)
* https://github.com/lujian101/LuaTableOptimizer
* https://github.com/EvandroLG/array.lua
* https://github.com/starwing/luaiter (librería funcional q permite definir patrones como funciones)(**Enrique**)
* https://luazdf.aiq.dk (Un conjunto de funciones útiles independientes entre sí: zero dependence)
* https://github.com/lovetoys/lovetoys (ECS Framework)
* https://github.com/rxi/lurker (Auto-swaps changed Lua files in a running LÖVE project) (**Antonio**)

UIs:

* http://webserver2.tecgraf.puc-rio.br/iup/ (a very complete UI for C,Lua, LED).
* https://github.com/linux-man/LoveFrames (Very nice look).
* https://github.com/linux-man/lovefs (File System with dialogs for LoveFrames)
* https://github.com/bakpakin/Editgrid (a dynamical grid for the world).
* https://hump.readthedocs.io/en/latest/ (Hump camera and something else)

about Graphs: (**Enrique**, for you)

* http://luagraph.luaforge.net (very old, but on which the others are based)
* https://github.com/chen0040/lua-graph (a slightly more modern, but I don't know if it's complete, I think it's based on the previous)
* https://github.com/hleuwer/luagraph (I think it's LuaGraph 2.0)

We will also need libraries for the visual representation of functions, histograms, etc.

* https://scilua.org (scientific computing and some others, e.g. connection with R)
* http://franko.github.io/graph-toolkit/graphics.html

Cuda (**Antonio**):

* https://github.com/willcrichton/terracuda

Multithreading (**Antonio**):
* http://lualanes.github.io/lanes/

Shuffle and remove agents collections:
* https://stackoverflow.com/questions/12394841/safely-remove-items-from-an-array-table-while-iterating

Additional sites related to Lua:

* https://www.geeks3d.com (**Antonio**, look at GeexLab). For example, they talk about the conversion of everything to Lua 5.4.
* http://www.luxinia.de
* https://love2d.org (videogames engine)
* https://github.com/love2d-community/awesome-love2d (Löve2D resources)
* https://lovr.org (a VR version of Love2D)