These instructions lead you through the process of integrating the Menu Starter Kit plugin into your project.

# Download and install the plugin

You can get the plugin in one of three ways:
1. Install it as engine plugin using the [Epic Games Launcher](https://www.unrealengine.com/marketplace/en-US/product/menu-starter-kit)
2. Download the [Release](https://github.com/MalteSchwitters/MenuStarterKit/releases) from GitHub 
3. Clone the repository and build the binaries yourself

Once you downloaded the files create a new folder named _Plugins_ in you project directory and copy the plugin files into this folder. Your projects folder structure should look like this:

````
Project
| Binaries
| Config
| Content
| Intermediate
| Plugins
  | MenuStarterKit
    | Binaries
    | Content
    | Intermediate
    | Resources
    | Source
    | .gitignore
    | MenuStarterKitPlugin.uplugin
    | README.md
| Saved
| Project.uproject
````

If you cloned the repository you will not have the _Binaries_ and _Intermediate_ folders. These will be generated when you compile the plugin. The editor should do this automatically when started.


# Setting up Input for the example

Open the project settings and navigate to Engine - Input. Add the following action mappings with a keyboard **and** a gamepad mapping of your choice: 
- Pause
- ShowFPS
- Quicksave
- Fire
- Jump

Add the following axis mappings with a keyboard **and** a gamepad mapping of your choice:
- TurnRate
- LookUpRate
- MoveForward
- MoveRight

# [optional] Remove the dashed outline around focused UI items
By default there is a dashed outline around the UI element that has user focus. You can remove this indicator if you want. To do this, open the project settings and navigate to _Engine _- _User Interface_. Set _Render Focus Rule_ to _Never_.
