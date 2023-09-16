# Community Shaders Base Package
This is the base package that loads all the custom shaders.

## DLL
This is the main dll in the repo that enables the replacement of vanilla shaders with new shaders. 

Can be found primarily in https://github.com/doodlum/skyrim-community-shaders/tree/main/src

## Shaders
The default shaders will be found in https://github.com/doodlum/skyrim-community-shaders/tree/main/package/Shaders.

These default shaders should be overwritten by feature specific shaders.

# Features
These are custom features that are loaded after the default CS install.
## DLL
To add a new feature, the DLL needs to be modified. See prior examples of adding new features for the full list. https://github.com/doodlum/skyrim-community-shaders/pull/83
* feature.cpp https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Feature.cpp

The main features should live here: https://github.com/doodlum/skyrim-community-shaders/tree/dev/src/Features
## Shaders
Shaders are stored in https://github.com/doodlum/skyrim-community-shaders/tree/dev/features

