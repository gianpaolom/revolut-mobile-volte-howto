<a href="https://www.buymeacoffee.com/gpm75" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/yellow_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a>

# Workaround to enable IMS registration and VoLTE on Pixel 7 Pro (and above)

## Disclaimer
I am not responsible for any damage, data loss, or unintended consequences resulting
from the use of this workaround.
This is a guide for advanced users.
Users apply these changes at their own risk.

## Requirements

- Android 16
- Developer Options Enabled
- Allow installing apps from unknown sources
- Shizuku: https://github.com/RikkaApps/Shizuku
- PixelCarrierSettings: https://github.com/iKirby/PixelCarrierSettings

Tested on: Pixel 7 Pro
It should probably on other Pixel devices that can install Android 16

## Step 1: Enable Android "Developer options" menu

- Go to `Settings > About Phone`
- Click repeatedly on "Build Number" until you get a notification saying that you are a developer

This add a menu at:
`Settings > System > Developer Options`

## Step 2: Install Shizuku

- download the latest APK from the release section: https://github.com/RikkaApps/Shizuku/releases/tag/v13.6.0
- install the APK (the system will ask permission to install from an unknow source)
- start Shizuku following the detailed instructions available here: https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging  
(Note: Both the phone and a stable Wi-Fi connection are required for the initial Shizuku pairing.)

## Step 3: Install PixelCarrierSettings

- donwlonad the latest APK from the release section: https://github.com/iKirby/PixelCarrierSettings/releases
- install the APK (the system will ask permission to install from an unknow source)
- start the app and grant it the Shizuku permission

At this point you can click on `Enable VoLTE` button to enable **4G/5G/VoLTE**
Another thing you might want to do is go to `Config overrides` and also click on `Show IMS status in SIM status` and `Enable VoWiFi`


## Test

You can check that everything worked going to `Settings > Network and Internet > SIMs > Revolut`:

- you should see your `Phone number`
- `4G Calling` option is visible (and you should enable it)
- `Wi-Fi Calling` is visible

Leave `2G network protection` on, and use the phone app to make a call. That should work.
You can further inpect using the phone app and its debug menu typing `*#*#4636#*#*` and verify that **IMS status** is **registered** and **VoLTE** and **VoWiFi** are **provisioned**.

## Final considerations
- Persistent State: This fix may not survive a phone reboot. If the device restarts, Shizuku and the overrides must be re-applied.
- System updates from Google may disable or break this workaround at any time.
