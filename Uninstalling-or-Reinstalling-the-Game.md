# Uninstalling or Reinstalling the Game

In case you run into issues or a situation where you feel like a fresh reinstall would be best, this page is for you.

## Switch

### Uninstalling

1. Delete the following plugins in `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/`
    - `hdr-launcher.nro`
    - `libstage_alts.nro`
    - `libstage_config.nro`
2. Navigate to `sd:/ultimate/mods` and delete the following folders
    - `hdr`
    - `hdr-assets`
    - `hdr-stages`

### Reinstalling using the Launcher

The easiest way to reinstall on the Switch is to use the HDR launcher to do the heavy lifting. **Note** that this process will take a **long** time and requires an internet connection and the ability for your internet to access GitHub. You don't have to babysit the process, just make sure your Switch doesn't die while it's running.

1. Delete any plugins in `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/` that are **not**
    - `hdr-launcher.nro`
    - `libarcropolis.nro`
    - `libnro_hook.nro`
    - `libsmashline_plugin.nro`
    - `libstage_alts.nro`
    - `libstage_config.nro`
2. Navigate to `sd:/ultimate/mods` and delete the following folders
    - `hdr`
    - `hdr-assets`
    - `hdr-stages`
3. Navigate to `sd:/` and create a `downloads` folder there if one does not exist - full path is `sd:/downloads`
4. Launch the game
5. The HDR launcher will throw an error, this is expected and fine
6. Tap "Install HDR"
7. Sit back and wait for it to finish

**Note** that the Switch may pop up a message at some point during the process saying that the script is taking a long time to finish. This is fine, just tell it to continue.

**Also note** that if you don't follow step 3, Smash will crash back to the Switch home screen after tapping "Install HDR".

### Manually

If you'd rather reinstall manually, then

1. Delete any plugins in `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/` that are **not**
    - `hdr-launcher.nro`
    - `libarcropolis.nro`
    - `libnro_hook.nro`
    - `libsmashline_plugin.nro`
    - `libstage_alts.nro`
    - `libstage_config.nro`
2. Navigate to `sd:/ultimate/mods` and delete the following folders
    - `hdr`
    - `hdr-assets`
    - `hdr-stages`
3. Follow the [installation guide](https://github.com/HDR-Development/HewDraw-Remix/wiki/Installing-the-Game)

## Emulator

### Uninstalling HDR

1. Navigate to `sdmc` or `sdcard`
2. Delete all plugins in `atmosphere/contents/01006A800016E000/romfs/skyline/plugins/`
    * **Note** you probably want to keep `libone_slot_eff.nro` and/or `liblocal_latency_slider.nro`
3. Navigate to `ultimate/mods` and delete the following folders
    - `hdr`
    - `hdr-assets`
    - `hdr-stages`

### Reinstalling using the Launcher

The easiest way to reinstall on emulator is also to use the launcher. This process won't take as long as the Switch, but the launcher's progress bar is broken on some machines, so it may appear stuck when it's not. Be patient and the process will finish eventually.

1. Follow the steps for [uninstalling HDR only](https://github.com/HDR-Development/HewDraw-Remix/wiki/Uninstalling-or-Reinstalling-the-Game#uninstalling-hdr)
2. Open the HDR launcher
3. The HDR launcher will throw an error, this is expected and fine
4. Tap "Install HDR"
5. Sit back and wait for it to finish

### Manually

1. Follow the steps for [uninstalling](https://github.com/HDR-Development/HewDraw-Remix/wiki/Uninstalling-or-Reinstalling-the-Game#uninstalling-hdr)
2. Follow the HDR section in the [installation guide](https://github.com/HDR-Development/HewDraw-Remix/wiki/Installing-the-Game#emulator)