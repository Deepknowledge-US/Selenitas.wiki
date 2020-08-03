In this example we are going to init the simulation with 3 agents in the virtual environment. The color of an agent determines if it has the capability to clone itself (pink for those how are capable) In each iteration the agents move randomly, increment its age in 1 and if they are too old they die. There is also a chance to clone itself in each iteration (only for pink agents)

```lua
local Agents_Collection = require 'Engine.classes.class_collection_agents'
local Params            = require 'Engine.classes.class_params'
local utils             = require 'Engine.utilities'
local ask               = utils.ask
local setup             = utils.setup
local run               = utils.run
local rt                = utils.rt
local fd_grid           = utils.fd_grid
local create_patches    = utils.create_patches

-- After the imports, we create an instance of Params and define our custom functions and variables if need it.

Config = Params({
    ['start'] = true,
    ['go']    = true,
    ['ticks'] = 300,
    ['xsize'] = 15,
    ['ysize'] = 15,
    ['stride']= 3
})

-- This function applies to an agent a random turn in clock direction, then the agent advance a number of units 
-- equals to Config.stride

local function wander(agent)
    rt(agent, math.random(360))
    fd_grid(agent, Config.stride)
end

-- Agents has an "age" parameter to simulate its age, this function increment in 1 its value and kills the agent 
-- when it reach 51 years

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

-- A list "iteration:number of agents" to be shown when simulation ends.
local histogram = {}

setup(function()

    -- "create_patches" encapsulates the creation of the patches collection.
    Patches = create_patches(Config.xsize, Config.ysize)

    -- Create and populate a collection with 3 agents. Each agent will have the parameters specified in the
    -- table (and the parameters obteined just for be an Agent instance)

    Agents = Agents_Collection()
    Agents:create_n( 3, function()
        return {
            ['xcor']    = math.random(Config.xsize),
            ['ycor']    = math.random(Config.ysize),
            ['head']    = math.random(360),
            ['age']     = 0,
            ['color']   = 'pink'
        }
    end)

    -- All agents will advance in its faced direction a number of units equals to Config.stride 

    ask(Agents, function(agent)
        fd_grid(agent,Config.stride)
    end)

end)

run(function()

    -- A custom stop condition. We stop when there are no agents alive (The system wil automatically stops when the number of ticks is reached, so we do not have to specify it).

    if Agents.size == 0 then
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

    table.insert(histogram, Agents.size)

end)

```