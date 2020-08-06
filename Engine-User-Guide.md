# Introduction

Selenitas is a tool that allows users to work with multiagents systems and define their own models. To do so, it offers a series of structures and methods that try to facilitate this task.


# Start a new project

At the moment, you can create simulations in both a graphical or non graphical environment.
If you do not need the graphic engine you can create a new file with `.lua` extension in the `Examples_without_graphical_engine` folder, otherwise (graphical environment needed) you must create a folder with the name of your project inside the `Examples` directory. This new folder must contain a `main.lua` file to define the project.


This `.lua` file should contain 4 main parts:
* **Imports** block.
    * Some imports are needed to work with collections (keep reading for more information).
* **Custom functions** block.
    * After the imports, users must write their functions if needed.
    * By now, it is necessary that at this point the user creates an instance of class `Params`. This instance will contain parameters that will be used in the simulation, besides allowing the user to create his own input parameters for the system (You can find an example a few lines below).
* **Setup** block.
    * In the setup block, users must define the initial configuration of the system. This is usually the place where the collections to be worked on and their appearance should be defined. This function is executed once at the beginning of the simulation.
* **Run** block
    * The run block is where we tell agents what to do in each iteration. It is executing until the number of iteration equals ticks (defined by the user in the `Params` class instance)

### Imports

Let's start by importing a series of classes that we will use to define the model.

```lua
local Patches_Collection = require 'Engine.classes.collection_patches'
local Agents_Collection  = require 'Engine.classes.collection_agents'
local Links_Collection   = require 'Engine.classes.collection_links'
```



This will import the collections, one of the bases of the tool. 
The collections are composed of a set of elements and a series of methods to act on them. At the moment we offer three different types of collections:
* _Agents_: agents that can move around the world.
* _Links_: agents that connect two of the other agents.
* _Patches_: agents that cannot move and provide an underlying topology for the other agents (a discrete division of the geometry and how the different units are interconnected).


It is also necessary to import the utilities file, which contains some functions that will be needed.
After that, we can call the functions in the file.


```lua
local utl = require 'Engine.utilities'

utl.fd(agent,3)
utl.rt(agent,45)
```


As the functions in this file will be widely used, for convenience we propose to create local variables that encapsulate these calls.
This allows to call these variables directly. For example:

```lua
local utl = require 'Engine.utilities'
local fd  = utl.fd
local rt  = utl.rt


fd(agent,3)
rt(agent,45)
```

All these imports must be transparent to users in future versions.


### Custom functions and initial parameters of the world
The recommended action at this point (after imports) is to create a `Params` class instance. This instance allows users to specify the dimensions of the space in the simulation or to create new sliders or entries in the GUI (the latter only for a graphical environment).

```lua
Config = Params({
    ['start'] = true,
    ['go']    = true,
    ['ticks'] = 200,
    ['xsize'] = 15,
    ['ysize'] = 15
})
```
This five parameters are essential at the moment, since some functions use them to work.
If you need more parameters to work, you can create your custom `Params` instance, or adding a new parameter to an already created instance: 

```lua
Config.new_param = 'some_value'
```

It is also possible to create new elements in the interface (only in a graphical environment). In the next example we are creating a slider named `'a_prob'` with valid values in range `[0,1]` , a step of `0.1` and a current value of `0.5`:

```lua

Config:create_slider('a_prob', 0, 1, 0.1, 0.5)

```

**Important**: Note the difference between **creating a new parameter and calling a function to create new elements** in the graphical interface.
In the first case we are using `.` , in the second case we need to use `:`. This is inherited from lua lenguage.

### Setup fase


The setup block is defined by the `setup` function, being this the place where we must create the collections we are going to work with. This function is executed once at the beginning of the simulation and is in charge of generating the initial configuration of the system. The only entry it receives is an anonymous function that users must define according to their needs:

```lua 
setup(function()

    Config.num_agents = 10

    Agents1 = Agents_Collection()

    ...
end)
```
**Important**: It is necessary that the name that we give to the collections **begins by capital letter**, this will make that variable to be **global**, being able to be called by functions other than `setup`, otherwise (without the capital letter) the collection will only be visible inside the `setup` function. 


### Run fase

As it happened with the setup function, the run function receives as only parameter an anonymous function where we should define the behaviour of the agents during each one of the iterations.
The general stop condition of this method is fulfilled when the number of iterations has reached the number defined in Config.ticks (assuming that we have called _Config_ to our instance of the class `Params`).

If necessary, users can set their custom stop conditions at this point.

To stop the execution of this loop, it will be enough to give a value of false to the `go` parameter of our instance of the `Params` class:

```lua
run(function()

    if Agents.size == 0 then
        Config.go = false
        return
    end
    
    ask( one_of(Agents), function(x) 
        Agents:kill(agent) 
    end)

end)
```

**important** : The functions used in `run` **must have been defined previously** (hence we recommend to do this after the imports), if we try to call in `run` a function that we have defined later, this will result in an error.


# Collections and its types

### About Collections
At the moment, a collection is composed of three main parameters:
* An "id:object" table named `agents` that is used to quickly access the elements of a collection. 
* A "position:id" list named `order` that is used to establish the order of the elements of a collection in each iteration, as well as for certain checks. Note: It is possible that this table will disappear in future versions of the tool.
* A numerical value named `size` that represents the number of items present in the collection.

When we create a collection (Agents1 in this example) we have a structure that looks like this:

```
Agents1 = {
    agents = {},
    order = {},
    size = 0
}
```

The correct way to add an item to a collection is by using the `add` method of collections. This method updates the corresponding tables and will increase the `size` value of the collection.

```lua
Agents1:add(
    {
        [id] = "some_id"
    }
)
```

It is also possible to use the `create_n` method. See "Handling Collections" section for more info.


**Caution**: It is not advisable to add new elements to a collection using `Agents1["some_id"] = new_agent` and we should not try to add them to the `agents` table using `agents1.agents["some_id"]`, because although the element will be included in the `agents` table it will not be registered in the `order` list and the number of elements in the table will not be updated, which can cause a strange behaviour.


### About agents

The agents of which the collections are composed, are abstract entities with which we will try to imitate the components (real or virtual) of the system we are trying to simulate. We are considering three types of agents:
* `Mobil`:
    * Used when creating an instance of Agents_Collection. When adding agents to an existing collection, we can specify the parameters that these agents will have (valid for any collection), however there are a series of properties that are given by default and that will be overwritten in case the user specifies it. In the following example we can see the aspect of a collection to which we have added an element without attributes:

```lua

Agents1 = Collection_Agents()
Agents1:add({})

--[[ 

This results in:
Agents1 = {
   agents = {
       1 = {
           id      = 1,              -- Agents will have an id.
           pos     = {0,0,0,...},    -- Is a vector that defines the position of the agent in the world.
           color   = {0,1,1,1},      -- RGBA vector. By default agents are yellow.
           head    = 0,              -- The direction the agent is facing at.
           shape   = 'triangle',     -- The form of an agent. 
           size    = 1,              -- It is possible to change the size of the agents with this parameter
           visible = true,           -- By default agents are visibles.
           z_order = 1,              -- The order to be drawn
           label   = '',             -- Agents will have an empty label by default
           label_color = {1,1,1,1}   -- The color of the label
       }
   },
   order = {
       1
   },
   size = 1
}

]]--

```

These are the basic parameters, but it is also possible to add new parameters if necessary. To do so, just specify them inside the table while adding new agent:


```lua

Agents1:add({
    ['new_param'] = some_value,
    ...
})

```
This agent will have, besides all the previous ones, the new specified parameter.
The agents also have a series of methods, see the "API_Engine" section for more information.



* `Relational`

TODO

* `Cell`

TODO

# Handling Collections

To create a collection just create a variable that calls the corresponding class:

```lua

local Patches_Collection = require 'Engine.classes.collection_patches'
local Agents_Collection  = require 'Engine.classes.collection_agents'
local Links_Collection   = require 'Engine.classes.collection_links'

People = Agents_Collection()
Nodes  = Agents_Collection()
Links  = Links_Collection()
Grid   = Patches_Collection()
```

After this step, all the declared collections can make use of the associated methods to manage the agents it contains. But, for now, they're empty collections. There are two ways to populate an existing collection:

* By using the "create_n" method of collections.

  ```lua
   People:create_n( 100,  function()
       return {
           [param1] = val_1
           [param2] = val_2
           ...
       }
   end)
   ```

* By using the "add" method of collections.

   ```lua
   for i= 1, 100 do
       Nodes:add({
           [param1] = val_1
           [param2] = val_2
           ...
       })
   end
   ```
**Important**: Note that the **collection methods must be called using ` : `**. This is something that we inherit from the Lua language.


In the file `utilities.lua` we can find some basic methods inspired by NetLogo, they greatly facilitate working  with agent collections. Probably, the most important is `ask`, a method that allows to execute the same procedure (by means of an anonymous function) on all the elements in the collection:

```lua
ask( 
    Nodes,    
    function(x)
        x.xcor = 0
    end
)
```
The first parameter is the collection of nodes that will execute the procedure. The second parameter is an anonymous function that represents the procedure to be executed. In this case, all the agents from `Nodes` will set their parameter `xcor` to `0`.

In combination with `ask`, and in order to act on sub-collections of agents, we can apply some filtering 
function through the `with` method:


```lua
ask(
    Nodes:with( function(x) return x.param2 < 0 end ) ,
    
    function(x)
        x.param2 = 0
    end
)
```
This method receives an anonymous function as a parameter (in fact, a *predicate*, as it must return boolean values) and returns all the agents of the collection that satisfy it. For example, in previous case it returns all the nodes with a negative value in `param2`.

If we do not need all the agents from a collection but only a few of them, we can use another function inspired from NetLogo: `n_of`. This function receives a set of objects and returns `n` of them:


```lua
ask(
    n_of( 3, Nodes:with( function(x) return x.param2 < 0 end ) ) ,
    
    function(x)
        x.param2 = 0
    end
)
```

`n_of` randomly selects `n` (this value is passed as first parameter) agents from the collection. In previous example, 3 random nodes with a negative value for `param2` will update its value to `0`.


We can also nest `ask` calls. In this example we are asking all nodes to create a link with each other, generating a complete directed graph:


```lua
ask(Nodes, function(agent)
    ask(Nodes:others(agent), function(another_agent)
        Links:add({
                ['end1'] = agent,
                ['end2'] = another_agent
        })
    end)
end)
```

See Engine API section for more info about methods and functions.