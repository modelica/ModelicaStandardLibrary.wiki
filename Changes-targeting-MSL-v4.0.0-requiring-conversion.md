# Background

MSL v4.0.0 enables renaming, moving (and removing) of existing classes and components. In order to not break backwards-compatibility of existing user libraries based on MSL 3.x.y, it is required to provide conversion scripts.

# How to do it

First, make yourself familiar with the conversion scripts. The [description](https://github.com/modelica/ModelicaStandardLibrary/blob/master/Modelica/Resources/Scripts/Conversion/Description.txt), that comes with the MSL explains the four main conversion functions `convertClass`, `convertClass`, `convertModifiers` and `convertElement`.

## Renaming