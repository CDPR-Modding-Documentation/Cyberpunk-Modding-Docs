---
description: >-
  In this guide we will learn how to set up a Project in Wolvenkit, making a
  Pose in Blender, and getting it back into Wolvenkit, and then into the game.
---

# How to set up a Pose Project in Wolvenkit

First off, I want to thank Demon, for teaching me the basics for posing in Cyberpunk, without him I wouldn't even be able to do this, and for collaborating on this Guide.\
Then a big thank you to Presto, who has helped me immensely with understanding this all.<br>

**Now! Let's get started!**\
For the sake of this tutorial, I will create a Pose Pack called "Hound - Tutorial Poses" and work with that string of text in my files. For your own project, use something unique to you!\
\
So, you downloaded Wolvenkit, and now you want to click on "Create New Project"

<figure><img src="../../../../.gitbook/assets/WolvenkitMainviewforPoseGuide.png" alt=""><figcaption></figcaption></figure>

In the next Pop-Up, you name your project, and change the Author Name to yours, then click\
create.\
![](../../../../.gitbook/assets/Poses_namingofproject.png)\
![](/broken/files/pKf4L7XcD1iy3awjxCHT)

Your Layout will likely look a little different, but this is how it looks for me

<figure><img src="../../../../.gitbook/assets/poses_howwolvenkitlooks.png" alt=""><figcaption></figcaption></figure>

Right Click on Archive and Create a new Folder:\
<img src="../../../../.gitbook/assets/poses_howtocreatenewfolders.png" alt="" data-size="original">

After you click Finish, the Archive Directory will now look like this:<img src="../../../../.gitbook/assets/poses_creatednewfilestructure.png" alt="" data-size="original">

Click New File under the Home Button, this will bring up a new window, search for json, and name it localization, then click create.\
![](../../../../.gitbook/assets/poses_howtoaddanewfile.png)

The json file will be opened immediately, in here, you should click on the Cooking Platform, change in to Platform\_PC and then click into the root section.![](../../../../.gitbook/assets/poses_howtosetuptheflocalfile.png)

This will open up a new thing, where, on the right side, you want to click the +<img src="../../../../.gitbook/assets/poses_howtoaddanewthingnthelocalfile.png" alt="" data-size="original">

This will open up a new window, search for "localizationper" to find "localizationPersistenceOnScreen (and then click create):\
<img src="../../../../.gitbook/assets/poses_editinglocalfile.png" alt="" data-size="original">

Then there is a new + sign, click it, and this will open:\
<img src="../../../../.gitbook/assets/poses_editingthelocalfile2.png" alt="" data-size="original">

Change "female Variant" to your pose pack name, and secondary key to "UI-Photomode-your-posepack-name, like so:\
<img src="../../../../.gitbook/assets/poses_whatneedstostaythesameandwhatchanges.png" alt="" data-size="original">

Once that is done, press ctrl + s to save it, and then you can close it.\
Remember how we got the json-file? Yeah, go back to "New File", but this time, you want to add a new "anim.AnimSet"-file. \
For this tutorial I will create a pose for a "male average" character, but the process is exactly the same for each bodytype. I name the file "pma" (for playermanaverage) and click create:<img src="../../../../.gitbook/assets/poses_howtoaddanimsfile.png" alt="" data-size="original">

Just like the file before, it will be opened already, but you will see the Depot Path on the right side empty. We need to fill this, so our poses know what to do.<img src="../../../../.gitbook/assets/poses_thedepotpathisempty.png" alt="" data-size="original">

As our pose is for the male average type, we need to fill this empty depot path, so now, in the asset browser, we search for "man\_base . rig" (PLEASE note that the space there is important, right click man\_base.rig, and copy relative path.\
<img src="../../../../.gitbook/assets/poses_letsfillthedepotpath.png" alt="" data-size="original">

And you guessed right! We will paste this into the empty Depot field, crtl + s to save, and then close the file.\
\
_&#x49;f you want to make a pose for fem body types, you would take the woman\_base\_rig._ \
_If you want to make poses for BOTH, add a new animSet file, name it something like pwa.anims, and do the same!_\
\
Now, take both, the localization file, and the new pma file, and drag them into the houndtutorialposes folder, so it looks like this:\
![](../../../../.gitbook/assets/poses_movethemupinthefolders.png)

Right Click on pma.anims, export and export it with default settings.![](../../../../.gitbook/assets/poses_exporting.png)

And that's it! Your Pose Project is ready to be filled with poses!\
There are a few ways to go about it, but let's first set up the Blender Project.
