**OBSOLETE**<br/>
**Ark-tools import has been replaced by Savegame importing. It no longer requires installing _ark-tools_ and supports importing mutation counts. See [the importing page](https://github.com/cadon/ARKStatsExtractor/wiki/Importing-Creatures#savegame-importing) for more informaion.**

***

If you play single player or have access to the saved Ark from the server you can use ark-tools to import all tamed creatures in bulk.

## Setup
1) Download [ark-tools](https://github.com/Qowyn/ark-tools/releases/) and extract it to its own directory.
2) In ASB open **Settings** and go to the **ARK Tools Import** tab.
3) Tick **Update Creature Status** if you do not move creatures between servers.
4) Under **ark-tools executable** select 'Choose File' and navigate to the `ark-tools.exe` you extracted in step 1.
5) Under **folder for extracted save game** choose a new temporary directory for conversion output.
6) Under **ARK save-game files** add the path to the `.ark` file you wish to import.

## Use

1) The ARK must be saved before it can be imported:
   * `saveworld` for single-player.
   * `cheat saveworld` for servers, assuming you have admin access.
   * *Alternatively you'll just have to wait for an auto-save or server restart.*
2) In ASB select **File** -> **Importing from ARK-Tools** -> **Run default Extraction** to import all tamed creatures into your current library.<br/>Alternatively you can use **Run default Extraction and import file** to manage multiple libraries.

## Limitations

 * The current version of ark-tools does not support exporting mutation counters. This is awaiting input from the author.
