# Common Issues on the Switch

This page will cover some of the more common issues and their solutions for people playing on Switch consoles.

### I installed the game, launched it, and it's stuck on a black screen (or I rebooted the Switch and it's stuck on the boot logo)

#### Solution

Ensure you're on the latest Switch firmware. If so, reboot the switch. Remove it from the dock, hold the power button for a few seconds, and tap Power Options -> Restart.

If you need to update your firmware, then
1. delete `sd:/atmosphere/contents/0100000000000013`
2. update the firmware (**don't forget to update atmosphere and hekate as necessary**)
3. in the HDR launcher, tools -> install beta (or prerelease)
4. in the HDR launcher again, tools -> install prerelease (or beta)
5. launch HDR, and if you get a black screen again, reboot one more time

#### Explanation

HDR uses a custom HID (input) system module that causes the game to freeze on first boot and requires the latest firmware. This is known and expected.

### Moves and characters don't have any effects

#### Solution

Update or remove [One Slot Effects](https://gamebanana.com/mods/549058).

#### Explanation

One Slot Effects is required for certain skin mods to show their effects correctly. However, it's been updated several times recently, and old versions will cause the game to not render any effects at all.

### I get a mod conflict error when launching the game

#### Solution

Arcropolis generated a file at `sd:/ultimate/arcropolis/conflicts.json`. Look at the file using Notepad or any other text editor. You'll see something like

```
{
  "stage/training/normal/model/training_figures_set/model.numshexb": [
    "sd:/ultimate/mods/hdr-stages",
    "sd:/ultimate/mods/green screen"
  ],
  "stage/training/normal/model/training_base_set/training_grid_01_con.nutexb": [
    "sd:/ultimate/mods/hdr-stages",
    "sd:/ultimate/mods/green screen"
  ]
}
```

Generally, you almost always want to delete files out of the *non-HDR* folders. Very rarely, you may need to delete something out of an HDR folder, but you should probably ask in the Discord first.

In order to solve this particular issue, either

1. Delete the `green screen` mod, or
2. navigate to `sd:/ultimate/mods/green screen` and delete the two conflicting files from there.

#### Explanation

Arcropolis mods Ultimate using file replacement. So when two mods replace the same file and the conflict is not resolved, Arcropolis gets confused and will load one of them at random. To prevent this, Arcropolis generates a conflicts file that lists every file that conflicts and the parent mod folders that both contain this file.

Arcropolis's conflict examination is naive, though, so depending on how many conflicts you have, you may have to repeat this process multiple times.

### I get a skyline panic with error: Result code 514

#### Solution

You're missing the `sd:/ultimate/stage-alts` folder. Do a fresh installation of HDR (see [Installing the Game](https://github.com/HDR-Development/HewDraw-Remix/wiki/Installing-the-Game), *making sure* to download the game from one of the release repositories, **not** the code repository.

#### Explanation

This is a *very* common issue when people download HDR from the main code repo, as releases from that repository contain only the compiled code, not any of the required assets. All assets are required when installing HDR, so make sure to download from one of the two release repositories.

### My game crashes when I start a match

#### Solution

There are a few potential solutions here.

1. Delete `libsmashline_hook.nro` from `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/`.
2. Delete `libparam_config.nro` from `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/`.

#### Explanation

1. `libsmashline_hook.nro` is from older versions of HDR. This plugin still existing in your folder means you attempted to update HDR by downloading a new release instead of using the launcher.
2. `libparam_config.nro` is used by various moveset and character mods, as well as the CSK collection of mods. Unfortunately, this plugin hooks the same game functions as HDR, and is therefore completely incompatible with HDR, which also means moveset and character mods, as well as most of the CSK collection, are also incompatible with HDR.

### I can't jump / characters have no gravity

#### Solution

Copy over the `atmosphere` folder from an HDR release to your SD card, overwriting if it asks

#### Explanation

This is caused by a corrupt/incorrect exefs folder in Ult's atmosphere folder. Some non-HDR mods come with their own exefs folder, but HDR requires the exefs that it comes with.

### My game behaves oddly, and I just updated HDR and/or added and/or removed non-HDR mods

#### Solution

Odd behavior is usually caused by one of two things.

1. A corrupt/outdated Arcropolis cache.
2. Conflicting skin mods (that for some reason don't trigger Arcropolis conflict generation).

To solve these issues:

1. Delete `sd:/ultimate/arcropolis/cache`
2. Delete any skin mod(s) for the problematic character(s) where you've already had to resolve conflicts before

#### Explanation

1. For some reason, every now and then, seemingly randomly, Arcropolis's mod cache will corrupt or become outdated when mods change, leading to undefined and odd behavior. Deleting the cache folder will force Arcropolis to regenerate the cache based on the currently mods in the mods folder.
2. Arcropolis won't generate a conflict file for certain multi-slot skins that conflict with HDR, but only for certain slots due to the way HDR assets handle file sharing. So if you have a multi-slot skin for Joker, for example, and Arcropolis said it had a conflict on the down-tilt animation, it probably only listed that conflict for slot 1. You either have to go delete the down-tilt animation from all the other slots or delete the skin mod entirely.

### The game crashes when I'm unlocking a character

#### Solution

Unlock characters in vanilla Ultimate or import a [fully unlocked save](https://github.com/HDR-Development/HewDraw-Remix/wiki/Post%E2%80%90Installation-Recommendations#fully-unlocked-save).

#### Explanation

This is a known issue with the character unlock process in HDR.

### I see a message about the "HID system module" when I launch the game

#### Solution

Ensure you're on the latest firmware, then either
1. perform a [reinstall](https://github.com/HDR-Development/HewDraw-Remix/wiki/Uninstalling-or-Reinstalling-the-Game), or
2. copy the `atmosphere` folder over from the latest HDR release (either [beta](https://github.com/HDR-Development/HDR-Releases/releases/latest/download/switch-package.zip) or [prerelease](https://github.com/HDR-Development/HDR-Prereleases/releases/latest/download/switch-package.zip)), overwriting or merging if asked

If you go with option 2, then you need to copy the files over using Hekate USB Tools or by plugging the SD card into a PC.

**Either way**, once you finish with one of the solutions, attempt to launch HDR again. It will get stuck on a black screen. At this point, completely reboot the switch (or reboot to payload), then launch the game again.

#### Explanation

HDR uses a custom HID module to modify the stick gate values of GameCube controllers for better game feel. Sometimes, this module doesn't install properly, or a user deletes it due to firmware compatibility issues without know what it is. The game *is technically* playable without this module, but GameCube controller users will most likely notice issues.