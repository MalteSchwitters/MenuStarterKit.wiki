## Extending the savegame

**BP_Savegame** already contains some common data like save metadata, current level, player location and rotation and a savegame screenshot. To add your own data, you only need to add new variables to **BP_Savegame**. These variables will be filled in your character blueprint in the **OnSavegameSave** function.


## Editing the character

Open your character blueprint and go to class settings. Add the interface **BPI_SavableCharacter**. This will add two new functions and one event:
- OnSavegameLoad (event)
- OnSavegameSave (function)
- GetSceneCaptureComponent2D (function)

![](https://lh5.googleusercontent.com/CRF6kbbFvVDazAGzzIkqOm4Me5KnyYX7tbwWAgs0Mcfc9zwYz4zsp8J4lZzV8WH2MwFNrFSspmpjQSNaeBpf_qku7Vd3zsDP0obaoV3mm1L6rqH0jAeCkZKrxe_IvoyDQmG1czgd)

To trigger loading the savegame add a **OnCharacterLoad** function call in the **Begin Play** event of your character. **OnCharacterLoad** is a function of **BP_GameInstance**.

![](https://lh6.googleusercontent.com/zuLrHq-sL6ceaSb4Rb1SV5IiAbwPCLXQ5-nrv6zSlT8Mf_8h17DkNcnx8Nxu2hcztJqAN9BioqZcEo4hqtCHYs1pvXDGZdXK2z9Ou9IAtnZZu_Q8QEO9SGuG8NdhBgN-8zUsiGD4)


## Implementing the Save and Load functions

The function **OnSavegameSave** is supposed to collect and write all data to the savegame. Actor location and rotation are already automatically saved in the save functions. **Savegame In** is the **BP_Savegame** reference you want to save. Fill your new variables here. If you don’t want to save any additional data, just connect the Savegame In and the **Savegame Out** pins.

![](https://lh4.googleusercontent.com/wBPaTPu1UiDXYQEYxECsJx6UARedJOI47Tddu6WRRxDkZW-CsIuzB7fAL28SQBrtTNEYXmjWbaDivC20P3w7XyZeoz-dD-lhBAayMcu1xjQwDN-l9J0-Bne0zbj8B2ph9tmewoq6)

Now add the **OnSavegameLoad** event in your event graph and implement it. This is an event and so you have to add it like you would add the **Begin Play** event. This event is supposed to restore all saved data from the savegame. Unlike the saving you also have to restore the player location and rotation! You can just copy the event from **BP_Character** and then extend it.

![](https://lh6.googleusercontent.com/jNBNlpbxCTvHPpW3V38vuiK7UbDBBs89iTpxfU3g2KsdbOtJuVFBkcZTT0kNfqyptE7B5siSArjX4GD1_Z5HGHmiafQR0lel6y071zmymeqoL2H4Saf-XBpp-1d27FcL6LZR1ZPE)


## Implementing the GetSceneCaptureComponent2D function

Add a **SceneCaptureComponent2D** to your character and attach it to your camera. This component is responsible for creating the savegame screenshot and should be placed in front of your camera.

![](https://lh4.googleusercontent.com/WMoLRsqImuXIWaQrh5ViZFKoSQ2-0JFp8U4DvJJoUCvz0oiTts9rx8kKV3o5185kcvqi8M6VsBCxNB_5rHj9XRARQ-sthHMybVapiBJpXdeoHuSiZFm22b4AVYvi7aLvTd258mIG)

To get an optimal thumbnail image, go to the component properties and set **Capture Source** to **Final Color (LDR) in RGB**. For performance reasons uncheck **Capture Every Frame** and **Capture on Movement**.

![](https://lh6.googleusercontent.com/b5npCvVw7rQe8OHxrfCt7JA_Zf5nPyuj6NQYGiYL4GFeIK-g2dXNVkkbn-3g1_cOs9-aqsuA1ltW9c7ARqFLPrBsJZs65y7h3AhgllI4zpnbyo6w3DN4syPpzEYyHnNqV9SOG0bG)

The function **GetSceneCaptureComponent2D** should return a reference to this **SceneCaptureComponent2D** you just added.

![](https://lh3.googleusercontent.com/2777vuMyjqyLtPNuY3ARD9W5Jqmdar8SI5B2mqJywy-4v7EpRDyzWzSroK4nqMP_BTAh2xnD9Za60drQFXSdsWX0NWdjaD5Oph2nySnaFnpuRyuGp_0l16qgkfQDOYXgONbVeNBZ)


## Saving your game

Now you only need to trigger the saving process. Add an input action and implement it as shown in the image below. You can use one of the three functions:

- SaveAsQuicksave (one slot)
- SaveAsAutosave (five slots)
- SaveAsManualSave (inf slots, used by save selection menu)

This example shows the implementation of a quicksave function.

![](https://lh4.googleusercontent.com/8HBKgJjf9rqi3HryKvIwteE-VQmUZwSCAw-BLn5uiDWdHQ53Xu431WSMqWj09pTdXN7bHNAVAhdwYUq0v8Z75MfaOAcHBtcPfSQPQ6NNOoVSL-FDu2DNl6V2LtFCChIxrwU-GgKb)


## Example: Saving a score variable

In this example we will add a new variable called score to our character and save it. I assume you followed the steps above. First add the variable to your character and add an input event to increase its value. Also add a print function to display the new value after it was increased.

![](https://lh4.googleusercontent.com/0BkpVV_52XQPTPBBMseT0ACe_OyACc-WK0d2xBDOViiEwuc4YF3vPlEN869DB1yaRSJfYeHLvvXFuxkBA8o4H82mcBKQ_iUCrsKMrFE4ie74l26EM14q9UvvcH9n63yrXj1ulb0d)

Now that we have our score, we need to save it. Add a new variable **SavedScore** to **BP_Savegame**. You can name the variable however you want of course.

![](https://lh5.googleusercontent.com/yf1GtoiStl10iY_ivps2PU8IppJXRZkXgePOgQUUFTMiICo5MBzYYfatGXac1w2nAc-BmiTRGl7jYb-m4B1yDEE3giX1ILlDb3ru69NntfdiT1smF7LfmMB6ptATPU6VSFj5ZftK)

Open the **OnSavegameSave** function of your character and set SavedScore to the value of your characters **Score**.

![](https://lh6.googleusercontent.com/CeqDVX23YYmDsXAd1j0S1VdXgnIBv61XLv0kfSlHfqkM5VAUx5eyBSkCitrtgtL2boqoUPKVWFLQ7-cRpiqaiOG_2ta6DO53kCqVDVbx-v3sjpvv_OBXljJcBnH_Tf2EEFV27LIB)

Go back to your event graph and in your **OnSaveGameLoad** event fill the characters **Score** with your **SavedScore**. You can of course add this after the actor location and rotation.

![](https://lh5.googleusercontent.com/XCDNcyKPkJMk6NIN2ajeE7wJHEgRP6z1CwNlEiZarXgPFH7lkD5-DXUlpLcx56ZfGWTuH9FNO-Au4bT8s2EmW2YacRFqNRfrCW_lU84JkmZ1bDuqJTHOmcQ5vS0GhdpLyF08m4L7)

Finaly add a print call **after** the call to **OnCharacterLoaded** to display the value of **Score**

![](https://lh5.googleusercontent.com/iAiWVEKN8ia51YXBx5WXGSPK8LVSrbXBrrd65JH4_y-n7JXo6RE4e8C8J16CiBI1IyJSxL5c8u9Vc2_dIvSjtBUtYc9EPVJudZJo2PstVY94G6TDOwV75sDMtYsOIDCPBG9_1jh_)
