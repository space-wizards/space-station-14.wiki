# Spriting for SS14 

## Intro
Spriting for SS14 should be a simple process if you are already familiar with how spriting works in _SS13_. If you don’t, I highly recommend you checkout [this](https://wiki.ss13.co/Spriting) wiki page on spriting for _SS13_, but I'll go over the basics quickly. SS14 is mostly using premade sprites from the beautiful [CEV-Eris](https://github.com/discordia-space/CEV-Eris) codebase, but we welcome any custom sprites as long as there’s a use for them and they fit the overall theme of SS14. 

Most sprites are a series of 32x32 images stored in a grid. The end shape will always be square in some format so 2 x 2 (inhand-left), 3 x 3, 4 x 4, and so on. 

In SS13, sprites are stored in a .dmi file, which is a compressed file of many images, along with a bit of code to define the images animations, directions, etc. In most SS13 codebases, sprites are sorted into 4 main folders. **mob**, **obj**, **effects**, and **turf**. 

## RSI Format

The RSI format is SS14’s alternative to dmi files. The difference is whereas .dmi is a file, in SS14 .rsi is a directory that can be opened easily in file explorer.

_An example .rsi file for a Laser Cannon._

![An example .rsi file for a Laser Cannon.](https://media.discordapp.net/attachments/277256016045932544/631946387419824149/explorer_3wSmy64rpI.png?width=400&height=183)


A typical rsi folder will contain any pngs used for the sprite, along with a meta.json file to signify direction, animation, and designation. This is the full documentation for rsi folders, which you will need to understand if you are making custom sprites for SS14. However if you are just porting over sprites from SS13 it is not required reading.


### Converting .dmi files to .rsi files

For starters, make sure you have Python installed and setup correctly. 

Download the latest release of rsi.py by opening a command prompt as administrator and running “pip install rsi.py byondtoolsv3“ (If pip is not installed or not working, see this article. 

You can also download rsi.py manually from the GitHub Repo.

Put whatever dmi file you want to convert in the folder, then use shift + right mouse button and click “Open command prompt window here” Then simply run the command :

`rsi from_dmi -c "Taken from LINKTOCODEBASE" -l "CC-BY-SA-3.0" ./input.dmi ./output.rsi`


`-c` Is for copyright info, and should credit the codebase the dmi file is from.

`-l` Is for license info. This needs to match the license of the project you're importing from. The license needs to be a valid SPDX identifier. Most codebases use `CC-BY-SA-3.0` but if you’re unsure you should always check.

`./input.dmi` Replace “input” with whatever the dmi file you want to convert is called. You could also just put the full path to the dmi file if you so wished.

`./output.rsi` Is what you want the outputted rsi folder to be named.

If you have done everything correctly, the tool should spit out a beautiful rsi directory that should be ready for import into SS14. 


### Committing to SS14

Sprites for SS14 are stored at the main SS14 repo in “Resources/Textures/”. The textures folder is well organized. To add your sprites to the repo, just open a pull request, and it will be reviewed by one of our staff members.







### Useful Links

SS14 Website - https://spacestation14.io/

SS14 Discord - https://discord.gg/Nuhqjd4

Goonstation Guide to Spriting for SS13 - https://wiki.ss13.co/Spriting

RSI Documentation - https://github.com/space-wizards/RSI.py/blob/master/spec/RSI.md

CEV-Eris Codebase - https://github.com/discordia-space/CEV-Eris 
