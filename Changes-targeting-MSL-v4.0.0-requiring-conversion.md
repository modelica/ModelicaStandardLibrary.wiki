# Background

MSL v4.0.0 enables renaming, moving (and removing) of existing classes and components. In order to not break backwards-compatibility of existing user libraries based on MSL v3.x.y, it is required to provide conversion scripts and unit tests.

# How to do it

First, make yourself familiar with the conversion scripts. The [description](https://github.com/modelica/ModelicaStandardLibrary/blob/master/Modelica/Resources/Scripts/Conversion/Description.txt), that comes with the MSL explains the four main conversion functions `convertClass`, `convertClass`, `convertModifiers` and `convertElement`.

Secondly, have a look at the changes of [#2850](https://github.com/modelica/ModelicaStandardLibrary/pull/2850/files), that serve as an example.

## Renaming a class/component name

1. Rename the actual class/component name.
2. In the MSL, adapt all references of that class/component/modifier name.

## Changing the value

1. Rename the actual class/component name.
2. In the MSL, adapt all references of that class/component name.

## Moving a class

1. Cut the Modelica text of the actual class and move it to the desired new location.
2. In the MSL, adapt all references of that class name.

## Removing a class

1. Cut the Modelica text of the obsolete class and move it to the new location in [ObsoleteModelica4.mo](https://github.com/modelica/ModelicaStandardLibrary/blob/master/ObsoleteModelica4.mo). (Note, have a look at [ObsoleteModelica3.mo](https://github.com/modelica/ModelicaStandardLibrary/blob/master/ObsoleteModelica3.mo) if ObsoleteModelica4.mo was not yet created.).
2. In the MSL, adapt all references of that obsolete class name.

## Testing

3. Add you conversion to the conversion script [ConvertModelica_from_3.2.3_to_4.0.0.mos](https://github.com/modelica/ModelicaStandardLibrary/blob/master/Modelica/Resources/Scripts/Conversion/ConvertModelica_from_3.2.3_to_4.0.0.mos).
4. Add a simply unit test model to [ModelicaTestConversion4.mo](https://github.com/modelica/ModelicaStandardLibrary/blob/master/ModelicaTestConversion4.mo) relying on the old class/component/modifier name of MSL v3.x.y.
Take a look at the existing unit test models _ModelicaTestConversion4.Fluid.Dissipation.Issue2780_ or _ModelicaTestConversion4.Mechanics.MultiBody.Issue2425_ for how unit test models should be designed. The unit test model does not need to be physically meaningful, since the only purpose is the test of automatic conversion. If necessary, rebuild the library package structure.
5. Load MSL v4.0.0 in your Modelica tool, provided it supports conversion.
6. Load ModelicaTestConversion4 in your Modelica tool and run the conversion. Do not save the converted package ModelicaTestConversion4, since we want to have the original version under test.
7. Prove that the conversion was succesful by running a model-check, initialization or simulation.
8. Commit and push your changes to a new branch and open the pull request as usual. (Note, there will be no CI task testing the automatic conversion).