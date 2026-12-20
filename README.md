# Background Guard (KernelSU WebUI)

🪬Stop unwanted apps from running in the background, auto-starting at boot, or draining battery. Manage everything from a clean WebUI inside the KernelSU manager.

🪬After opening an app and clearing recent data apps still runed on my background, some aggressive apps even managed to autostart after boot and stay running on background.

🪬Unwanted apps like music converter,random games stayed on background active consuming more powe and making my device slow asf. 

**This module will Make Your device smooth,fast  and  best battery life perf by reducing shitty unwanted background apps**


## Features

- **Restrict**: blocks background running and boot auto-start, and force-kills the app when you leave it or the screen turns off
- **Disable**: freezes an app completely so it can't launch at all
- **Allow**: restores Android's default behavior
- **Running, All apps and Blocked tabs**, with RAM usage, search, and User/System filters
- **Force stop**: kill any app instantly, or kill all blocked apps at once
- **M+**: turn the guard off to restore all defaults while keeping your rules
- **Auto restore**: disabling or removing the module restores everything
- 

## Install

1. Flash `bgguard-webui.zip` in KernelSU (or a compatible fork).
2. Reboot.
3. Open the module's WebUI from the manager.

## Default rules

Telegram, Rush Rally 3, Facebook Lite, Instagram Lite, `com.facebook.services` and `com.facebook.appmanager` are set to Restrict on first install. Change them anytime in the WebUI.

## restricted

## Notes

- Restricted apps won't deliver notifications while blocked.
- Avoid disabling system apps  If one breaks boot, disabling the module won't undo it, unless u delete the conf or have a bootloop protector module.
- Config lives in `/data/adb/bgguard/` (`rules`, `guard_on`).
  

## Requirements

KernelSU (ksu) or any ksu forks. Magisk support Not Yet available but porting it to magisk is zero click easy.
