# Post-Installation Recommendations

After HDR is successfully installed, there are several things you can do.

## Additional Mods

**Note:** If you plan to play online, ensure that all your mods are wifi-safe. This includes on emulator. Even though emulator players can't get "banned", non-wifi-safe mods will still cause desyncs and disconnections, resulting in being unable to play.

### Skin Mods

Most skin mods are compatible with HDR, with potentially minor conflicts. See the [section](https://github.com/HDR-Development/HewDraw-Remix/wiki/Switch-%E2%80%90-Common-Issues#i-get-a-mod-conflict-error-when-launching-the-game) on how to resolve conflict errors.

Some skin mods require an additional plugin called [One Slot Effects](https://gamebanana.com/mods/549058). Installation is as simple as extracting the atmosphere folder from the OSE download to your SD card.

Skin mods should be installed just as they are in vanilla Ultimate:

<img width="300" height="192" alt="image" src="https://github.com/user-attachments/assets/5c23efb8-0aad-4c8c-b65e-fc00847f793a" />

### Music Mods

1. Download [Sma5h Music](https://github.com/Deinonychus71/Sma5hMusic/releases/latest)
2. Download the [base HDR Sma5h music pack](https://github.com/user-attachments/files/25080072/HDR.Music.Sma5h.base.zip)
3. Follow the directions in the HDR music pack

Any issues, ping Nibbs in the HDR discord (sorry, bud).

### UI Mods

UI mods tend to be hit or miss whether they work with HDR or not. Most font mods seem to be okay. It's usually a matter of trial and error.

### Stage and Custom Character/Moveset Mods

Stage and custom character / moveset* mods are **incompatible** with HDR.

\* Custom characters / movesets *can* be compatible with HDR, but the mod author must develop them with HDR compatibility in mind. For more info, see [this FAQ](https://github.com/HDR-Development/HewDraw-Remix/wiki/Frequently-Asked-Questions#do-custom-characters--movesets-work)

### Latency slider / frame buffer mods

The Switch version of HDR comes with a built-in arena latency slider. Use your dpad to configure your frame buffer while in an arena.

Citrusy emulator users can download the [local latency slider](https://github.com/saad-script/local-latency-slider/releases/latest). This plugin lets you see ping between you and your opponent (if they're also using the plugin) on the local wireless CSS, as well as adjust your FPS and frame buffer using the dpad. If your machine can't consistently reach 120 FPS, you can press X to switch to 60++ mode, which removes 1 frame of input delay.

**Note** that adjusting FPS is incompatible with the new SSBU Sync delay mod (built into the latest HDR prerelease), and you **will** experience issues if attempted.

## HDR Launcher Setup for Emulators

Switch users get the HDR launcher by default, but emulator users need to set it up manually.

1. Download the [launcher](https://github.com/techyCoder81/hdr-launcher-react/releases/latest)
2. During setup it will ask for your emulator executable. This will be `exe`, whatever *actual* executable file you use to launch the emulator. **Not** the shortcut on your desktop.
3. Next, it will ask for your sd card folder. **Note** that when you're selecting this folder, you need to **single click** on the folder you want, **then** click Open
    - It's the `sdmc` folder or `sdcard` folder in your emulator's data folder, depending on your emulator
4. The launcher should open and show your current HDR and launcher version numbers in the top right

## Optimizing Emulator Configuration

### Citrusy emulators

If something in this section isn't called out, don't touch it.

1. Click Emulation -> Configure -> Graphics
2. Set API to Vulkan
3. Set Device to the correct GPU
4. Set Vsync to Immediate
5. Click Advanced
6. Set Accuracy Level to Normal (or Balanced, for some emulators)
7. Enable Use async presentation (**NOTE** that if you experience crashing, disable this option and try again)
8. Disable Use async shader building

The following settings you can set according to your preference and PC performance

1. Click Emulation -> Configure -> Graphics
2. Set Resolution, Window Adapting Filter, Anti-Aliasing Method, and FSR Sharpness to your desired setting
3. Click Advanced
4. Set Anisotropic Filtering to your desired setting

### Dragony emulator

If something in this section isn't called out, don't touch it

1. Click Options -> Settings -> Graphics
2. Set Graphics Backend to Vulkan
3. Set Preferred GPU to your graphics card

The following settings can be set according to your preference and PC performance

1. Click Options -> Settings -> Graphics
2. Set Resolution Scale, Anti-Aliasing, Scaling Filter, and Anisotropic Filtering to your desired setting

## Fully unlocked save

A fully unlocked save is highly recommended for emulators and Switch.

### Emulator Save Import

1. Download the [save](https://github.com/user-attachments/files/25080046/100_save_data-1.zip)
2. In your emulator, right click Smash and click Open Save Data Location
3. Extract the `save_data` folder from the zip file into this location

**Note:** If you already have a `save_data` folder in this location, that's your existing save data. If you want to save it, copy it somewhere else before copying the new save_data in.

### Switch Save Import

TODO (but tldr - use Checkpoint)