# Changing voice directions translations #

This article describes how to edit translations for voice directions.

## Abstract. ##
MAPS.ME uses for voice direction guidance TTS (Text To Speech) subsystems of iOS and Android. So to change voice direction guidance it's enough to change its translation in a text file and regenerate some other files.

## How to create PR with improved voice directions translations? ##

**Preliminary steps**

To edit sound text file you need:
* To have python 2.x;
* To have Ruby 2.x; 
* To have Twine;
If you don't have some of the tools please install them.

**Update sound texts**

If you want to improve voice directions translations:
* Edit https://github.com/mapsme/omim/tree/master/data/sound.txt file
* Generate some files by running https://github.com/mapsme/omim/tree/master/tools/unix/generate_localizations.sh
* Check that everything works correctly
* Create a PR with two commits: (a) sound.txt (b) generated json files

