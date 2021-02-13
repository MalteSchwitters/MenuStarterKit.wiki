These instructions lead you through the process of integrating the Menu Starter Kit plugin into your project.

## Download and install the plugin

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

## Set the game instance

Now open the project settings and navigate to _Project - Maps & Modes_. Set the _Game Instance Class_ to **BP_GameInstance** and the Game Default Map to **MainMenuLevel**.

![](https://lh4.googleusercontent.com/d6pjh6jl6dJpIuD93wSpJ3jnFxIzPRVHZ5zDzvcOVMxDP5F-FQbnpr8IJsgGi0GC4kc_SvFj0KsGFUymYkg8v2fWfiuSwqSYktH9DJGzem5UIIqKXQRnyV64i9XNshYW1sdRo2Pc)

## Set up input for the example

Open the project settings and navigate to Engine - Input. Add the following action mappings with a keyboard **AND** a gamepad mapping of your choice: 
- Pause
- ShowFPS
- Quicksave
- Fire
- Jump

Add the following axis mappings with a keyboard **AND** a gamepad mapping of your choice:
- TurnRate
- LookUpRate
- MoveForward
- MoveRight

![](https://lh5.googleusercontent.com/2LnV9USAl91eXpEhpio6pQaiAZGPlzmGES1SMNKvUlW7ZvtlrW_9iqkhXWDpeELG1QL_kQDKmMUdV75L8lZgCMXP3cOT3E6GCH-wIsizs_edVXaPzSBG7uzuDteHxQAuhdgVFw03)

## [optional] Remove the dashed outline around focused UI items
By default there is a dashed outline around the UI element that has user focus. You can remove this indicator if you want. To do this, open the project settings and navigate to _Engine - User Interface_. Set _Render Focus Rule_ to _Never_.

![](https://lh3.googleusercontent.com/sgwzO4Ua06XwUF_s3oYAxVhX8OTjdtiPGWvlxyGB4wVP2TKBex_n5Xkq5RX5WEWDaua1Cc5RawFP--43N1gpK-JDQ6fZKbBiN9eoD2S9teLpm4roTzO5ZL7nPROrHbdHCdiJt43a)

## Testing the menu
Open the map **MainMenuLevel** in _MenuStarterKit/Levels/_ and press play. You should now be able to use the functionality shown in the demo projects and video. Play and test it and then continue with the other tutorials to configure the menu.