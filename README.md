this is a GitHub repository compiling all of the information that i have learned about underdogs and how to use the tools that i used

if you have any information that you would like to add to this then please make an issue on the github page. there is prob a better way to do this but i dont know how

all image credits go to their respective owners (pls dont sue me)

1. ### tools

unity explorer fork https://github.com/yukieiji/UnityExplorer (sadly with the new episode 2 update this tool has broken)

asset ripper https://github.com/assetripper/assetripper

UABEA https://github.com/nesrak1/UABEA

IL spy https://github.com/icsharpcode/ILSpy

warning these forks that i have found are not the best ones out there i do not know what the best ones are so dont ask but i dont know



### 2\. information

### 2.1 customization system

#### 2.1.1 stencil system

after the episode 2 the stencil system has changed so i will have to do more research



#### 2.1.2 bubbles

all of the different icons for the different colors of bubles in the pimp your mech sections have different texture2d's

the actual files that the game pulls from when rendering the bubble in game is green

https://imgur.com/a/BHifbp2

### 2.1.3 colors

all of the colors in the customization system are different material files. i dont know how to edit these

the colors sometimes have shaders applied to them

i presume the polish system is just a shader however have not verified this

### 2.2 MP information

using unity explorer and clicking on a physics prop with the mouse pointer feature will resault in its parent to be called "Boolean result" i assume this is because the way it spawns is a tickbox in unity but i am no expert

if you untick your physics base with unity explorer you get a very weird effect that can bee seen by other players

if you delete the physics base of another player their arms and bubble will move but the torso and legs will stay there

you can delete the barriers of a cage and go into a match that is currently running (i have trolled people with this many times)

if you go through the entrance door of both cages in the twins map you can be in two fights at the same time

i do not know how to spawn things. this is because i have little to no knowledge about the unity engine, take everything here with a large heaping of salt



### 2.3 FMOD/SOUND

this game uses the Fmod sound system for its audio and this can be exploited to have custom sounds

### 2.3.1 Fmod bank tool

this is a tool that lets you extract and compile the fmod .bank files

i have tested a few things and i will (hopefully) update this GitHub page with a better way to categorize what .bank files hold what sound

i have modified the games sounds before and i might make a mod to do this on someone else's copy of the game



### 3.tutorial

both of these tutorials need a steam copy of the game

### 3.1 how to replace textures (wip)

for this section you need both UABEA and asset ripper



**installation**



UABEA

1. go to the UABEA GitHub https://github.com/nesrak1/UABEA
2. go to the releases page and install "uabea-windows.zip" from the latest release

3\. extract the zip file and move the files to a place where you will remember

Asset Ripper

1. go to the asset ripper GitHub https://github.com/assetripper/assetripper
2. go to the releases page and install "AssetRipper\_win\_x64.zip" from the latest release

3\. extract the zip file and move the files to a place where you will remember



### 3.1.1 asset ripping

1. open the library page for underdogs and open the game directory (cog>manage>browse local files)
2. open "Underdogs\_Data" and find "data.unity3d" this file contains all of the assets excluding sound
3. use UABEA to open the data.unity3d file. it will prompt you on if you want to decompress into a file or into ram, decompressing into a file will be easier later on when recompiling.

4\.  create a folder in a separate location and press "export all". select the newly created folder and UABEA will export a large amount of files in that location

5\.  open asset ripper and navigate to the settings page (file > settings). make sure that "image export format" is set to png and click save at the bottom of the page

6\.  use "open folder" (file > open folder) to open the folder that you exported all to earlier

7\.  while asset ripper is loading make a new folder. this folder is the folder that will contain all of the exported assets

8\.  navigate to "export all files" (export > export all files) and select the newly created folder.  once this folder is selected click "export primary content" (underdogs is a large game so depending on how powerful your computer is it might take a while)

9\.  in the folder you extracted the files to there will be a large amount of folders, the folder with the textures is called "Texture2D"



now that you have your assets ripped you can edit them however you wish.





### 3.1.2 editing and recompressing





texture2d's



we will use the image that i slapped together in libresprite as an example on how to replace a texture2d



1. find the texture2d you want to replace and copy it to a different directory
2. edit the texture2d to your liking (if you are using the example sprite, download it from the top of this page (code > download zip))
3. open the ramdump that we created during the asset exporting process with UABEA and click on the info button
4. hit ctrl + f to open the search tool, then put in the exact name of the original file (capitalization matters!!!)
5. make sure that the asset you want to replace is selected then open the plugins menu
6. use the "edit texture" plugin and near the bottom of the page there should be a row titled "texture" with a button next to it that says "load"
7. click on load and select the edited image, dont forget to hit save
8. hit ctrl + s and a window should show up explaining how to properly save
9. exit the info menu and hit save on the main UABEA window, the window will freeze for a moment however it is normal
10. now we need to check that the file properly saved before we spend 20-30 minuets recompressing the data.unity3d
11. repeat steps 3-5 and click export texture to verify that the texture was properly replaced
12. navigate to the compress menu and then compress the file, make sure to name it "data.unity3d" (this takes a long time)
13. after it finishes compressing the file rename the original file to something else and put the new files in its place



note: this is a unstable process and it prob wont work and i made this mostly so that it would be written down somewhere instead of being forgotten























































### 

