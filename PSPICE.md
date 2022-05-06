## Model undefined
Missing library from the simulation profile

## Pay attention to this
- 10^-3 = M = m != Meg = meg = 10^6
- Parameters should be placed between curly braces `{}` as the **value** of the component.
- When using a logarithmic scale in the simulation profile, the *step-size* becomes a *points per decade*, hence **larger** than 1.
- In the output file (e.g. for THD analysis), the parameter value is right *after* the results.
- `xx parameter is used to define itself`, this happens when you use a parameter in its own definition, such as `RL = {RL}`.
- `Undefined parameter: xx` happens when you try to use a parameter (in your simulation profile or as a component value) that as not be defined.

## My Capture/PSpice software keeps on crashing and reinstalling it changes nothing
If even reinstalling the software does not help, it might be a configuration file problem.
Navigate to the INI File Location that is written in the bottom box of Capture when you start it.
It might be one of the following:
- `C:\SPB_Data\cdssetup\OrCAD_Capture/17.2.0/`
- `C:\Users\your_user_name\AppData\Roaming\SPB_Data\cdssetup\OrCAD_Capture/17.2.0/`
Delete the file `Capture.ini`.

If it does not solve your problem, try another configuration file that might be located in one of the following locations:
- `C:\SPB_Data\cdssetup\OrCAD_PSpice/17.2.0/`
- `C:\Users\your_user_name\AppData\Roaming\SPB_Data\cdssetup\OrCAD_PSpice/17.2.0/`
And delete the file `PSpice.ini`.

One those two probable has some messed up content that makes the software crash (a wrong path, corrupted characters and whatnot). When uninstalling, those configuration files are usually kept back so that your personal settings are not lost if you want to ever reinstall the software. In this case, this feature is not desirable though `¯\_(ツ)_/¯`