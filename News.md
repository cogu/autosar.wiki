# Documentation

_2019-11-05_

I will make a refactor step where I will extract port and comspec classes from submodule autosar.component and move them into a new submodule named autosar.port.
This change might break your existing code but should be easy to fix by simply changing autosar.component.RequirePort to autosar.port.RequirePort and doing the same for ProvidePort.
After making this change and updating some of the documentation I will finally merge to master and tag the release as 0.3.6.

_2019-08-06_

After being away from the project due to lack of time I have now started working on a new documentation structure.
I plan to spent on average 1 hour/day on this effort for the next month or two.

# Code indentation change

_2017-11-18_

The current indentation of the autosar source code is 3 spaces. Since PEP8 uses 4 spaces I've decided to go with 4 spaces instead. This change in the source code will take place over a period of time in the feature/ar4_api branch.

# Filters are replacing packages in toXML, saveXML methods

_2017-11-03_

I've decided to deprecate the usage of the packages argument when generating XML (saveXML/toXML).
Instead I have introduced the filters argument that is more versatile than packages. The filters argument can do the same as packages argument but it also has the capability of filtering out specific elements in the workspace. It also supports the wildcard character '*' that can be used to match any package or element name.

Starting from autosar 0.3.4, instead of writing something like this:

`ws.saveXML('SomeComponent.arxml', packages=['ComponentTypes'])`

You should write this instead:

`ws.saveXML('SomeComponent.arxml', filters=['/ComponentTypes'])`

Filters can contain slashes so that you can filter out sub-packages, like this:

`ws.saveXML('DataTypes.arxml', filters=['/DataTypes/BaseTypes'])`

When a filter string ends with a package name like above, it is implicitly treated as

`ws.saveXML('DataTypes.arxml', filters=['/DataTypes/BaseTypes/*'])`

The asterisk is a wildcard that can be used to filter out all elements (or sub-packages) at a certain level.

Note: Partial wildcard matching (Like "DataTypes/PartialName_*" is not yet supported)

The packages argument will continue to exist in the saveXML, toXML methods for now but will be converted internally to a corresponding filters arguments.
