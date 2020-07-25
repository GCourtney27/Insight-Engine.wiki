# Utility Macros
* `MACRO_TO_STRING(macro)` - Stringifies the macro provided to it. Useful when making directories out of build config macros
* `IE_BUILD_DIR` - Expands to the currently active build directory.
* `IE_BUILD_CONFIG` - Expands to the currently active build configuration of the project. The same name as the folder used to build too for the currently active configuration in the _Bin_ folder.
* `IE_IS_STANDALONE` - Defined if the project is currently in a configuration that allows launching from the executable.

# Build Configurations
There are four build configurations. Their details are listed here.

## Debug
* For engine development use this to place breakpoints and run from the code editor. 
* This configuration will launch a debug console only available to engine development.
* Defines:
> `IE_DEBUG`

## Release
* For debug standalone builds. Use this configuration for launching from the executable found in the build directory (Usually in the Bin folder in the root directory of the project). To debug graphics in external editors such as PIX, it is recommended you build and launch using this configuration.
* This configuration will launch a debug console only available to engine development.
* Defines:
> `IE_RELEASE`
> `IE_STANDALONE`

## Engine-Dist
* For engine distribution. This option will run the editor without the debug console window and can be launched with the standalone binary found in the build directory.
* Defines:
> `IE_RELEASE`
> `IE_STANDALONE`

## Game-Dist
* Build with this configuration to fully launch your game a standalone application. All performance optimizations are turned on and world editors are disabled.
* To disable code for distribution of the game, use the engine defined macro `IE_STRIP_FOR_GAME_DIST`
* To enable code for the distribution of the game, use the engine defined macro `IE_ADD_FOR_GAME_DIST`
* Defines:
> `IE_RELEASE`
> `IE_STANDALONE`
> `IE_ADD_FOR_GAME_DIST`
> `IE_STRIP_FOR_GAME_DIST`