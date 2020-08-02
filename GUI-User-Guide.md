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
```

`set_world_dimensions` defines the size of the space to be visualized. This is expressed in pixels. If you want to use a different unit, a
`set_coordinate_scale` function is provided.

After this, references to the `setup` and the `run` functions must be provided. **The `setup` function must return the list of agents used in the simulation.**

On top of these mandatory configurations, additional settings can be provided, as specified in the API Reference.

After the graphic engine has been properly configured, the `GraphicEngine.init` function must be called. This will start the graphic engine using the configurations specified.

# API Reference

The basic usage has been explained, following there is a full API reference for the graphic engine.

* `init`
    * **Description**: inits the graphic engine using the configurations specified.
    * **Parameters**: None
    * **Returns**: `nil`

* `set_world_dimensions(width, height)`
    * **Description**: sets world space in 2D, using pixels as unit. For using different units, provide an scale using the `set_coordinate_scale` before calling this function.
    * **Parameters**:
        * `width` (number): the width of the space.
        * `height` (number): the height of the space.
    * **Returns**: `nil`

* `set_coordinate_scale(factor)`
    * **Description**: allows scaling the world space for using units different to pixels. Must be called before setting the world dimensions. This scale also affects agents' positions.
    * **Parameters**:
        * `factor` (number): the scaling factor. Must be a positive number.
    * **Returns**: `nil`

* `set_background_color(r, g, b)`
    * **Description**: sets the world background color in RGB format. If this is not called, the background color will be black.
    * **Parameters**:
        * `r` (number): Red channel of the color. Must be in the 0..1 range.
        * `g` (number): Green channel of the color. Must be in the 0..1 range.
        * `b` (number): Blue channel of the color. Must be in the 0..1 range.
    * **Returns**: `nil`

* `set_setup_function(func)`
    * **Description**: sets the simulation setup function.
    * **Parameters**:
        * `func` (function): The setup function. It must return a reference to the agents used in the simulation.
    * **Returns**: `nil`

* `set_step_function(func)`
    * **Description**: sets the simulation step function.
    * **Parameters**:
        * `func` (function): The step function.
    * **Returns**: `nil`

* `set_time_between_steps(time)`
    * **Description**: sets time to be waited between each of the simulation steps. Useful for visualizing fast simulations.
    * **Parameters**:
        * `time` (number): the time in seconds to wait before each step. It must be a positive number.
    * **Returns**: `nil`

* `set_simulation_params(params)`
    * **Description**: sets simulation parameters that can be exposed via the UI. The parameters exposed can then be modified using UI controls automatically created by the graphic engine.
    * **Parameters**:
        * `params` (Params): simulation parameters object. Check the `Params` class of the simulations engine for more information.
    * **Returns**: `nil` 


