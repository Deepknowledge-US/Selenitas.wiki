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