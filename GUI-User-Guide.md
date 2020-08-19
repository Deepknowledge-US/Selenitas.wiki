# Introduction

Selenitas is bundled with a graphic engine which allows to visualize implemented simulations, as well as provides UI controls to modify simulation parameters and settings with ease. The source code for this graphic engine can be found under the `Visual` folder.

The purpose of the following guide is to show the usage of this graphic engine. After this, a full API reference is provided with each of the functions the graphic engine exposes.

# Usage

Examples of usage can be found under the `Examples` folder.

First of all, the graphic engine must be included in each of the files it is used in. This can be done by adding the following line on top of the file:

```lua
local graphicengine = require 'Visual.graphicengine'
```

After this is done, the graphic engine can be configured before being started. **The following configurations are mandatory**:

```lua
GraphicEngine.set_world_dimensions(width, height)
GraphicEngine.set_setup_function(setup_func)
GraphicEngine.set_step_function(run_func)
GraphicEngine.set_simulation_params(Config)
```

`set_world_dimensions` defines the size of the space to be visualized. This is expressed in pixels. If you want to use a different unit, a
`set_coordinate_scale` function is provided.

After this, references to the `setup` and the `run` functions must be provided. The `set_simulation_params` provides the simulation parameters.
On top of these mandatory configurations, additional settings can be provided, as specified in the API Reference.

After the graphic engine has been properly configured, the `GraphicEngine.init` function must be called. This will start the graphic engine using the configurations specified.