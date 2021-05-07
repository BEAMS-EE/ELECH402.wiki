## Model undefined
Missing library from the simulation profile

## Pay attention to this
- 10^-3 = M = m != Meg = meg = 10^6
- Parameters should be placed between curly braces `{}` as the **value** of the component.
- When using a logarithmic scale in the simulation profile, the *step-size* becomes a *points per decade*, hence **larger** than 1.
- In the output file (e.g. for THD analysis), the parameter value is right *after* the results.
- `xx parameter is used to define itself`, this happens when you use a parameter in its own definition, such as `RL = {RL}`.
- `Undefined parameter: xx` happens when you try to use a parameter (in your simulation profile or as a component value) that as not be defined.