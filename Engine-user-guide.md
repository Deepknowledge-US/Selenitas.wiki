# Introduction

Selenitas is a tool that allows users to define their own models. To do so, it offers a series of structures and methods that try to facilitate this task.

In this guide we will explain how to use each of them.

# Start a new proyect

To start a new project you just need to create a new file with ".lua" extension.

If you don't need the graphic engine you can create the file in the "Examples_without_graphical_engine" folder, otherwise you must create a folder with the name of your project inside the "Examples" directory. This new folder must contain a "main.lua" file to define the project.


First of all we must import a series of classes that we will use to define the model.



``` 
     local Agents_Collection = require \'Engine.classes.collection_agents\'

     local Links_Collection = require 'Engine.classes.collection_links'

     local Patches_Collection = require 'Engine.classes.collection_patches'
```


This will import the collections, one of the bases of the tool. 
The collections are composed of a set of elements and a series of methods to act on them.


We offer three different types of collections: Agents, Links and Patches.


It is also necessary to import the utilities file, which contains a number of functions that will be needed.


```local utl = require 'Engine.utilities'```


After that we can call the functions in the file like this:


```
utl.fd(agent,3)
utl.rt(agent,45)
```


As the functions in this file will be widely used, for convenience we can create local variables that encapsulate these calls:

`local fd = utl.fd`
`local rt = utl.rt`

Now we can call these variables directly:

`fd(agent,3)`
`rt(agent,45)`

All these imports must be transparent to the user in future versions.

Now we are ready to start.


# Handling Collections

To create a collection we just need to create a variable that calls the class we need:

`People = Agents_Collection()`
`Nodes  = Agents_Collection()`
`Links  = Links_Collection()`
`Grid   = Patches_Collection()`

You have two ways of populate an already created collection (Notice that collection methods must be called using ":"):

* By using the "create_n" method of collections.

     `People:create_n( 100,  function()  `
         `return {`
             `[param1] = val_1`
             `[param2] = val_2`
             `...`
         `}`
     `end)`

* By using the "add" method of collections (If you want to add more than one agent you can use a for bucle).

     `for i= 1, 100 do`
         `Nodes:add({`
             `[param1] = val_1`
             `[param2] = val_2`
             `...`
         `})`
     `end`

In file "utilities.lua" we have some methods inspired by NetLogo, and they are necessary to work with collections. It's the case of "ask", a method that applies an anonymous function to all elements in the set passed as the first parameter.

`ask(  `
    `Nodes, `
    
    `function(x)  `
        `x.xcor = 0    `
    `end`
`)`

The first parameter is the collection of nodes we created earlier. 
The second parameter is an anonymous function that sets the parameter xcor of nodes to 0.


As the function "ask" receives a set of elements as the first parameter, we can apply some filtering 
function if we need:

`ask(  `
    `Nodes:with( function(x) return x.param2 < 0 end ) , `
    
    `function(x)  `
        `x.param2 = 0    `
    `end`
`)`

The "with" method of the collection receives an anonymous function as a parameter and returns all the agents of the collection
that satisfy the expression of the function. In this case, all the nodes with a negative value in an hypothetical param2 are returned.

Maybe we do not need all agents with a negative value in param2, maybe we only need a few of them, in this case we can use another
function inspired by NetLogo: "n_of". This function receives a set of objects and returns n of them.


`ask(  `
    `n_of( 3, Nodes:with( function(x) return x.param2 < 0 end ) ) , `
    
    `function(x)  `
        `x.param2 = 0    `
    `end`
`)`


"n_of" is a function that randomly selects n agents in a set of agents. 
After this call to "ask" function, 3 random nodes with a negative value for param2 will update its value to 0.


We can also anidate this calls to "ask":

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

