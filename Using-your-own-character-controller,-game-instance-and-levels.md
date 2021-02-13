## Editing the character/controller blueprints

Add a new input action in your project settings to open the pause menu. You can add the input events either to your character or your controller. You can just copy all these blue functions from **BP_Character**, but make sure the red event node is still correct after copying. If not, delete it and place the event again.

![](https://lh5.googleusercontent.com/fBNILozGebGPWtwB2JLND8eBcd9koqTH-UYhroFCF2Kz1NdJYqaoTqL6LvlKeV8a3n0eD6JENaterQ7KgUtY0TO8FGjbvFNvqaRwH227d9vsGZ55kxSQCGp3bpOfiTXOqPoULcyK)

In the **BeginPlay **event load the ini value for **FieldOfView** and apply it to your camera.

![](https://lh6.googleusercontent.com/6Z0pKIxu3Qskyimdh9d2XTAGllcSRKNQCbdqRK9dzhZSpPKnCgJD1q4sr4fvEhau8OGJCq6G8_wu_6Wu_8QOuuYqlDVhWQrOHN5bNB2dO1xEpk8upQFdeUTql5q9Oai99sB9hewE)

If you want, you can also add an fps counter with a simple input action and a single function call.

![](https://lh6.googleusercontent.com/JOkLXIwsacsPqJV_y2CPZN1kfaMmZVPNbe7G8qW7FTJQVYjVC-U4LUZpHgWbEnjCwCu5i2agvNKe2Mu0qesYLRfxGYmewYpJSt5Aiq_TucWAbYhaqlF1J6B0RwBoa2qWpBnRJ6Q-)

If you want to use the save system you have to make some more changes. These are explained in the save game tutorial.


## Configuring the level selection

The levels are defined in the data table **DT_Levels**. Every entry has a level name (editor name of the map), a display name (name to show in the UI), a preview image and a category. Levels are optionally grouped by category in the level selection. You can either set a level to be unlocked by default or make the player unlock it. Unlocked levels are saved in the savegame **GameProgress**. This is a special savegame, that does not show up in the save selection and is supposed to contain general data like unlocked levels, statistics and so on.

![](https://lh6.googleusercontent.com/aW-QCq4i5D8ZWXOJzLAkmEj7WJj4Tl0HMPflN8rGHFQykC67qiuJt3_TJt7zZibM5xvDdY6U0LDhAe90sUe0k3ExqdXpxSsZDtKFWNMoUIQUtQa7WpcwOvjK43hnygR5nRGzs-Kp)

If you want to define other categories, open **ELevelCategory **and set them as you want. Categories without levels in them will not show up in the level selection. If you only have levels of a single category the level selection will skip the category selection and show the levels directly.

![](https://lh3.googleusercontent.com/TaROE_2zYXZ5s8hzg1VoJVGqRgahURGLXCPe7zcknhkp4WcG-kNPhVJ8otCiQu3LXe6hLEpNPgnt1tvuOv7Gm6Oz6s5gA6LvDuUeZxL8juorIIX3_ELnEsgL8PGzRMN9mMt5k0uY)

## Using your own Game Instance

If you are using a game instance blueprint you need to reparent it to use **BP_GameInstance** as parent class. You cannot simply copy over the functions to your game instance. You have to reparent it! Otherwise features like the audio volumes or the save system will not work correctly. If you have a C++ game instance you can also reparent **BP_GameInstance** to your C++ game instance instead.

![](https://lh4.googleusercontent.com/dizCQdU8ox-ZSRrsLKkJwyMB1Xqhw8wTczLOC8LkushiDvk4btPxoMEdY-fVv47H16Pgp1yhpfl4bi5z03NSWEwOyIex-7FXHEI7yK6EXV6p2gRa9kpHl9M26PyvvLximloKaX_9)