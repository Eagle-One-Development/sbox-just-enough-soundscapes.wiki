## 1. FGD file
The FGD file is important because it will tell hammer what entities are available and what they do.

To get the FGD of JESS to load properly you need to create a seperate manually written FGD in your addon's FGD folder.

example file name for the dependency FGD:
>`{youraddonname}-dependecy.fgd`

that file should have a single line that is as follows:
> `@include "code/thirdparty/sbox-just-enough-soundscapes/config/sbox-soundscapes.fgd"`

This path obviously changes if your path to JESS is different.
its just important that the include points to the FGD in the config folder of JESS.

To check if hammer correctly loaded the FGD open up Hammer and press `File->Reload .FGD Files`

afterwards in the Entity tool. show `snd_soundscape_jess` if searching for `snd_soundscape`

If that is not the case open the ingame console in sbox. and see if it shows an error during FGD loading. if it indeed throws an error its likely that either an update broke something in the JESS fgd file or it didn't include it correctly.

`@Adesi` in the Eagle One discord to receive further help

## 2. Soundscape Asset file

To get the FGD to be recognized by the inspector it simply need to be copied from the JESS config folder to your addons config folder.

there sadly isn't a better way to do this currently. this needs to happen everytime JESS gets updated to be sure the Inspector works as expected.

## 3. Now that everything works
it is recommended to first make the soundscapes by following the Explaination of the [Soundscape Asset File](Sndscape-Asset-File.md)

And afterwards getting the Entities setup in Hammer using the [Entities](Entities.md) Page