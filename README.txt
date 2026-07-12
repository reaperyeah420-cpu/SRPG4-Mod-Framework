================================================================
  Space RPG 4 Modloader
================================================================

This tool patches your own legitimate copy of Space RPG 4 to add
modding support, then installs it on your phone or emulator.


REQUIREMENTS
------------

  Java JRE  -  https://www.java.com/en/download/

For installing on a phone, you will also need:
  - USB Debugging enabled on your phone (Settings > Developer Options)
  - Phone connected via USB in File Transfer mode
  - USB driver for your phone installed on this PC
    Samsung: Samsung USB Driver / Samsung DeX
    Others:  Google USB Driver via Android Studio


STEP 1 - GET YOUR GAME FILES
-----------------------------

First you need to pull the .apks bundle off your own phone, since
Google Play doesn't let you just download it from a website. The
easiest way is an app like APK Extractor, use it to get the .apks 
Then get that file onto your PC however you'd normally move a file over
USB cable, email it to yourself, upload to Google Drive, etc.

Once it's on your PC, rename it to a .zip extension and extract it.
Copy these 4 files into the input\ folder next to patcher.exe:

  input\base.apk
  input\split_config.en.apk
  input\split_config.pt.apk
  input\split_config.xxhdpi.apk


STEP 2 - RUN THE PATCHER
--------------------------

Double-click patcher.exe.

It will:
  1. Decompile base.apk
  2. Apply the modloader patches
  3. Recompile and sign everything
  4. Install it on your connected phone/emulator

If a previous patched build is already installed, it will be
upgraded in place so your save data and mods folder are preserved.
If the original Play Store version is installed instead, you will
be prompted before it gets uninstalled, keep in mind this will delete all your saves.


STEP 3 - ADD MODS
-------------------

Mods live in a subfolder of:
  Android/data/com.esaptonor.spacerpg4/files/mods/

Each mod is its own folder containing a mod.json file, for example:
  mods\my_mod\mod.json

Run push_mods.bat to push every mod folder sitting next to it (in
this same modloader folder) onto your connected device.

Hyperlane and planet/commodity changes only take effect on a NEW
game. Custom ships are rebuilt on every app launch, so they apply
to existing saves too, some mod changes are not handled well on existing saves
so I always recommend starting a new save to avoid the hassle.


OTHER FILES IN THIS FOLDER
-----------------------------

  ShipEditor.exe             Visual editor for a ship's weapon
                             hardpoints and hull collision points
                             loads a mod.json and lets you place them
                             on the ship's sprite instead of hand-
                             computing coordinates.

  Modding Documentation.docx   Full mod.json reference: every field,
                                its default, and what it does.

  planet_ids.txt             Every planet's ID (for planets entries)
                              and its system ID (for hyperlane
                              entries), with system/planet names so
                              you don't have to memorize numbers.

  Example Mod\                   A complete example mod (hyperlanes, a
                              custom commodity, and a custom ship)
                              you can look at or use as a starting
                              point.
