This tutorial shows you how to add another language to the menu. This only covers textual language in the menus and other blueprints. If you want subtitles for your dialogs you have to create your own widgets, but you can use the same framework for the translation.

The menu uses the UE4 localization dashboard. This is an experimental feature that is a bit wonky sometimes but overall does its job. You can find more information and a tutorial in this forum post. I won’t cover the usage of the dashboard here, so please give it a read before you continue with this tutorial.

![](https://lh3.googleusercontent.com/kLIZmkFx3Wy2XvFI1vl5uVLtiP7EvkFl5x6hLtDcYV58giVF1IBhvzfN-ZiFtzm8srP_nMDLfn2HDO23GriKbN3YwnGYuMSNN-FucUX-zQwkAfm3yRhun6IHcfJ_xN3lStH_I6WX)

## Adjusting the general settings widget

1. Navigate to _MenuStarterKit/UserInterface/Widgets/Settings/_
2. Open **WBP_SettingsGeneral**.
3. Select the language selection component and add your languages in the details. In 4. this case I added English and German.
4. Switch to the Graph perspective.
5. You should see two red comment boxes: One loads the currently selected language and the other changes it. Extend these to match the languages you added in step 3. The index of the switch statements and the UI component have to be the same for each language!

![](https://lh4.googleusercontent.com/LdEL30wq_DwA97e-_u9EtOtgw4nbRKvW-uwlWp8F3N0hsp5dDn8P6dVOiYko7dz6-wCxokA7BDURfSdq7hqCQRkqFNmXQGcl8jigPmBQEREFcN33sUTYFZj-W2EFLFpWKhIHBDJY)

![](https://lh4.googleusercontent.com/C_RSJ8zGJK1h_XKAnX69-U2BkiWVooU2dVTesfGfeX_fb2j9-LnvqVigJ7T2j__3lTq_gB92h0sgOGiOUgCjno9n7kLVV65KY4sTZR88sfZMRlgX_jBuD5aKrpD2e1Dgahk-H9gd)