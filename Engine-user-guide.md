# Introduction

Selenitas is a tool that allows users to work with multiagents systems and define their own models. To do so, it offers a series of structures and methods that try to facilitate this task.


# Start a new proyect

At the moment, you can create simulations in both a graphical or non graphical environment.
If you do not need the graphic engine you can create a new file with `.lua` extension in the `Examples_without_graphical_engine` folder, otherwise (graphical environment needed) you must create a folder with the name of your project inside the `Examples` directory. This new folder must contain a `main.lua` file to define the project.


This `.lua` file should contain 4 main parts:
* **Imports** block.
    * Some imports are needed to work with collections (keep reading for more information).
* **Custom functions** block.
    * After the imports, users must write their functions if needed.
    * By now, it is necessary that at this point the user creates an instance of class `Params`. This instance will contain parameters that will be used in the simulation, besides allowing the user to create his own input parameters for the system (you can find an example a few lines below).
* **Setup** block.
    * In the setup block, users must define the initial configuration of the system. Normally, this is the place where the collections to be worked on and their appearance should be defined. This function is executed once at the beginning of the simulation.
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


As the functions in this file will be widely used, for convenience we propouse to create local variables that encapsulate these calls.
This allows us to call these variables directly.

```lua
local utl = require 'Engine.utilities'
local fd  = utl.fd
local rt  = utl.rt


fd(agent,3)
rt(agent,45)
```

All these imports must be transparent to users in future versions.


### Custom functions and intial params of the world
The recommended action at this point (after imports) is to create a params class instance. This instance allows users to specify the dimensions of the space in the simulation or to create new sliders or entries in the GUI (the latter only for a graphical environment).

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
If you need more parameters to work, you can create your custom Params instance, or adding a new param to an already created instance: `Config.`


# Handling Collections

To create a collection just create a variable that calls the needed class:

```lua

local Patches_Collection = require 'Engine.classes.collection_patches'
local Agents_Collection  = require 'Engine.classes.collection_agents'
local Links_Collection   = require 'Engine.classes.collection_links'

People = Agents_Collection()
Nodes  = Agents_Collection()
Links  = Links_Collection()
Grid   = Patches_Collection()
```

You have two ways of populate an already created collection:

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
**Notice that collection methods must be called using ` : `.**



In file `utilities.lua` we have some methods inspired by NetLogo, and they are necessary to work with collections. It's the case of `ask`, a method that applies an anonymous function to all elements in the set passed as the first parameter.

```lua
ask( 
    Nodes,    
    function(x)
        x.xcor = 0
    end
)
```

The first parameter is the collection of nodes we created earlier. 
The second parameter is an anonymous function that sets the parameter xcor of each node to 0 in this example.


As the function `ask` receives a set of elements as the first parameter, we can apply some filtering 
function if we need it:

```lua
ask(
    Nodes:with( function(x) return x.param2 < 0 end ) ,
    
    function(x)
        x.param2 = 0
    end
)
```

The `with` method of the collection receives an anonymous function as a parameter and returns all the agents of the collection
that satisfy the expression of the function. In this case, all the nodes with a negative value in an hypothetical param2 are returned.

Maybe we do not need all agents with a negative value in param2, maybe we only need a few of them, in this case we can use another
function inspired by NetLogo: `n_of`. This function receives a set of objects and returns n of them.


```lua
ask(
    n_of( 3, Nodes:with( function(x) return x.param2 < 0 end ) ) ,
    
    function(x)
        x.param2 = 0
    end
)
```


`n_of` is a function that randomly selects n agents in a set of agents. 
After this call to `ask` function, 3 random nodes with a negative value for param2 will update its value to 0.


We can also anidate `ask` calls. In this example we are asking all nodes to create a link with each other, generating a complete directed graph:

```lua
ask(Nodes, function(agent)
    ask(Nodes:others(agent), function(another_agent)
        Links:add(
            return {
                ['end1'] = agent,
                ['end2'] = another_agent
            }
        )
    end)
end)
```



# Full example of a main file

In this example we are going to init the simulation with 3 agents in the virtual environment. The color of an agent determines if it has the capability to clone itself (pink for those how are capable) In each iteration the agents move randomly, increment its age in 1 and if they are too old they die. There is also a chance to clone itself in each iteration (only for pink agents)

```lua
local Agents_Collection= require 'Engine.classes.class_collection_agents'
local Params        = require 'Engine.classes.class_params'
local utils         = require 'Engine.utilities'
local ask           = utils.ask
local setup         = utils.setup
local run           = utils.run
local rt            = utils.rt
local fd_grid       = utils.fd_grid
local create_patches= utils.create_patches

-- After the imports, we create an instance of Params. After that, we define our custom functions
Config = Params({
    ['start'] = true,
    ['go']    = true,
    ['ticks'] = 300,
    ['xsize'] = 15,
    ['ysize'] = 15,
    ['stride']= 3
})


-- Representation of the world in a non graphical environment. It prints the patches labels which contains the number of agents in the patch
local function print_current_config()

    print('\n========= tick: '.. T ..' =========')
    -- Reset the labels of the patches
    ask(Patches, function(patch)
        patch.label = 0
    end)
    
    -- Each agent increments in 1 the value of the patch in its position.
    ask(Agents, function(agent)
        local target_link = Patches.agents[agent.xcor .. ',' .. agent.ycor]
        target_link.label = target_link.label + 1
    end)

    for i=Config.ysize,1,-1 do
        local line = ""
        for j = 1,Config.xsize do
            line = line .. Patches.agents[j..','..i].label .. ','
        end
        print(line)
    end
    print('=============================\n')
end


-- This function applies to an agent a random turn in clock direction, then the agent advance a number of units equals to Config.stride
local function wander(agent)
    rt(agent, math.random(360))
    fd_grid(agent, Config.stride)
end

-- Agents has an "age" parameter to simulate its age, this function increment in 1 its value and kills the agent when it reach 51 years
local function grow_old(agent)
    agent.age = agent.age + 1
    if agent.age > 50 then
        Agents:kill(agent)
    end
end

-- Only pink agents are capable of cloning themselves. Cloned agents only have a 10% chance of being pink.
local function reproduce(agent)
    if agent.color == 'pink' and math.random(5) == 1 then
        Agents:clone_n_act(1,agent, function(x)
            x.color = math.random(10) > 1 and 'blue' or 'pink'
            x.age   = 0
        end)
    end
end


setup(function()

    -- "create_patches" encapsulates the creation of the patches collection
    Patches = create_patches(Config.xsize, Config.ysize)

    -- Create a collection of agents
    Agents = Agents_Collection()

    -- Populate the collection with 3 agents. Each agent will have the parameters specified in the table (and the parameters obteined just for be an Agent instance)
    Agents:create_n( 3, function()
        return {
            ['xcor']    = math.random(Config.xsize),
            ['ycor']    = math.random(Config.ysize),
            ['head']    = math.random(360),
            ['age']     = 0,
            ['color']   = 'pink'
        }
    end)

    -- All agents will advance 3 units in the faced direction
    ask(Agents, function(agent)
        fd_grid(agent,Config.stride)
    end)

end)


run(function()

    -- A stop condition. We stop when the number of ticks is reached or when there are no agents alive
    if Agents.size == 0 or T == Config.ticks then
        Config.go = false
        for k,v in ipairs(histogram)do
            print('t: '..k,' n: '..v)
        end
        return
    end

    ask(Agents, function(agent)
        wander(agent)
        grow_old(agent)
        reproduce(agent)
    end)

    print_current_config()

end)



```
