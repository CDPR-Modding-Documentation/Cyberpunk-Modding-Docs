---
description: How to add new piercings to the character creator using ArchiveXL
---

# CCXL: Piercings

## Summary

Published: December 18 2026 by [icxrus](https://app.gitbook.com/u/R7jBoGTs0NQ60YSE39s5jrdLiei2 "mention")\
Last documented edit: [icxrus](https://app.gitbook.com/u/R7jBoGTs0NQ60YSE39s5jrdLiei2 "mention") on December 18th, 2026

This page will run through the template tutorial for how to add new piercing options to the character creator with ArchiveXL.

### Wait, this is not what I want!

* To learn more about the character creator, check [files-and-what-they-do](../../../files-and-what-they-do/ "mention") -> [character-creator](../../../files-and-what-they-do/file-formats/character-creator/ "mention")
* To learn more about switchers, check [ccxl-theory-switchers.md](ccxl-theory-switchers.md "mention")

## Requirements

* You have downloaded the [template project files](https://www.nexusmods.com/cyberpunk2077/mods/41558)
* Wolvenkit Version:[ 9.1.0 Stable or newer](https://github.com/WolvenKit/WolvenKit/releases)&#x20;
  * If you're working on this project on game version 2.5+ you need version 10.0.0+
* ArchiveXL Version [1.27.5 or newer](https://www.nexusmods.com/cyberpunk2077/mods/4198)
* [Blender](https://www.blender.org/) & [Cyberpunk 2077 Blender add-on](https://github.com/WolvenKit/Cyberpunk-Blender-add-on)
* 3D modeling knowledge or existing piercing models
* Ability to read

<figure><img src="../../../../.gitbook/assets/slow_down_kitten.jpg" alt=""><figcaption></figcaption></figure>

#### Shorthand

{% hint style="info" %}
PWA = Player Woman Average (female character)\
PMA = Player Man Average (male character)

inkcc = shorthand for "inkcharcustomization" files
{% endhint %}

## Step 0: Make a project

Start by making a new project in WolvenKit. Name your project.

Open your new project's root folder by clicking the yellow folder button on the top right of the project explorer: ![](../../../../.gitbook/assets/CCXL_hp_image1.png)

In file explorer, open and drag the template files into your project. It will show the files in WolvenKit's project explorer. If it does not, hit the blue refresh 🔄 button next to the yellow root folder button.

<figure><img src="../../../../.gitbook/assets/project-overview-ccxl-piercings.png" alt=""><figcaption></figcaption></figure>

***

## Step 1: Replace template folder & file names

{% hint style="info" %}
Check [this page](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/items-equipment/moving-and-renaming-in-existing-projects) on how to update file and folder paths inside the structure.
{% endhint %}

Next, we need to replace all placeholders of "moddername" and "modname" in the project.

{% hint style="info" %}
The template in a nutshell:

"**moddername**" — change this to YOUR NAME

"**modname**" — change this to a UNIQUE NAME for your mod\
Do not use the same name for multiple mods.
{% endhint %}

#### Updating the template names

* Locate the Archive section of your project explorer.
* Select the first folder, then right click and click Rename (or press F2).

<figure><img src="../../../../.gitbook/assets/ccxl_eyelashes_moddername.png" alt=""><figcaption></figcaption></figure>

* Change folder "moddername" to **YOUR OWN** modder name, and check the box "update in project files". I am using my own name in the example images.

<figure><img src="../../../../.gitbook/assets/ccxl_eyelashes_moddername_update.png" alt=""><figcaption></figcaption></figure>

* Change the folder "modname" to **a unique project name** for this project, and check the box "update in project files"

<figure><img src="../../../../.gitbook/assets/rename-ccxl-piercings.png" alt=""><figcaption></figcaption></figure>

WolvenKit's logs will print a list of places it updated the names.

{% hint style="warning" %}
**HELP!!! I goofed and didn't check the box to "update in project files!"**

Don't worry. Rename your folder back to the placeholder name and do **not** check the update in project files box. Then, rename it again to your new replacement name.

Remember to **check** the box this time before confirming.
{% endhint %}

Next rename the following:

* Rename the `.inkcharactercustomization` files by replacing `moddername_modname` with your name and the unique mod name, ensure "Update in project files" is checked.
* Repeat the above step for the `.app`, `.mesh` and `.morphtarget` files.
* Next, find the r**esources** folder in project explorer, at the bottom.

<figure><img src="../../../../.gitbook/assets/ccxl_eyelashes_xlfile.png" alt=""><figcaption></figcaption></figure>

* `CCXL_moddername_modname.xl` file - rename it like above, or use the same name your .archive will have.

***

## Step 2: Test your mod

Package and install your mod, open the game and check that everything is working in the character customization. Your option should appear in the switcher for piercings after all the vanilla options with the name "Your Piercing".

If not, run file validation on the project and fix any issues with the paths that show up. If there are no issues and things are still not working, check the [#troubleshooting](ccxl-piercings.md#troubleshooting "mention") section.

<figure><img src="../../../../.gitbook/assets/project_validation.png" alt=""><figcaption></figcaption></figure>

***

## Step 3: The .mesh and .morphtarget files

Next we will export all the `.mesh` and `.morphtarget` files. Tick "Export Garment Support" off for both of the exports.

Now's the time to make your custom piercings.&#x20;

The provided template `.mesh` and `.morphtarget` files contain all the vanilla piercings from the game combined together. You can use the submeshes to reuse the existing piercing models.&#x20;

* **Note:** some earrings are layered on top of each other.

### Step 3.1: The piercing models

#### **I have piercings from a PRC framework mod**

Great! You can completely skip the modelling part. This also applies if you have a ready Cyberpunk piercing model from elsewhere.&#x20;

All you need to do is:

* Export your PRC `.morphtarget` file. Tick "Export Garment Support" off for the export
* Export the template `.mesh` and `.morphtarget` files. Tick "Export Garment Support" off for the exports
* Import the `.morphtarget` files into Blender
* Delete all the submeshes from the template morphtarget
* Select all the submeshes from your PRC morphtarget
* Use the Blender add-ons "Change armature target" (make sure you tick the reparent to the armature check box) to transfer the submeshes to the template morphtarget

<figure><img src="../../../../.gitbook/assets/change-armature-target.png" alt=""><figcaption></figcaption></figure>

* Repeat for the other gender
* Then, continue from [#step-3.2-exporting-and-importing-from-blender](ccxl-piercings.md#step-3.2-exporting-and-importing-from-blender "mention")

#### Making piercings

**Keep these in mind when making your piercings:**

* Use the template morphtarget. Make all your edits **only** to the morphtarget file.
* Import the face morphtarget, so you can see where you are placing your piercings on the face (and how they morph to different face shapes).&#x20;
  * These are provided in the `raw/Player Heads` folder of your project. You can import them directly to blender.
* Import the template `.mesh` - this lets you access the materials to preview how the piercings will look and fix any possible issues with the [UVs](https://wiki.redmodding.org/cyberpunk-2077-modding/for-mod-creators-theory/materials/uv-mapping-texturing-a-3d-object).&#x20;
  * You can immediately delete the mesh files after import; you only need the material.
* Changing the location of a piercing drastically (if re-using vanilla), requires you to fix the weights and face morphs (shape keys).
* Create all your piercings as submeshes if you want to do more than 1 option. We will use chunkmasks to create different options.

{% hint style="warning" %}
Please note that you can only have 64 submeshes per mesh (count starts at 0).
{% endhint %}

#### **Vertex groups and weight painting**

Now that we have our model, it's an excellent time to fix the vertex groups and weight painting. We will use a donor morphtarget for this.

Reimport the `.morphtarget` from the template, it will be our donor. Since it contains all vanilla piercings and how they are weight painted, we don't really have to do anything regards to weight painting (unless your piercing is in a spot not covered by the vanilla piercings).&#x20;

* Select all the submeshes on the donor and press **CTRL + J** to combine them to one mesh.
* To prepare your piercing submeshes, we need to remove all the vertex groups from them.
  * Select all the submeshes on the piercing model.
* Press the **Scripting** button at the top of the Blender window to enter the scripting view. We're gonna use a simple helper script to clean out meshes.
* Click the "New" button

<figure><img src="../../../../.gitbook/assets/newscriptingfileblender.png" alt=""><figcaption></figcaption></figure>

* Paste this code into the editor:

```
import bpy
for obj in bpy.context.selected_objects:
    if obj.type == 'MESH':
        obj.vertex_groups.clear()
```

* Then click the play button to run the script

<figure><img src="../../../../.gitbook/assets/blenderscriptingplaybutton.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**I don't want to run a script!**

The code doesn't do anything except remove the vertex groups from your selected objects. You can confirm this yourself easily with one google search.

To do this manually, go through each submesh and delete all vertex groups in the data tab (green triangle).
{% endhint %}

Now that we have cleaned out the old vertex groups, we will transfer the data from our donor mesh.

* Select all your piercing submeshes. Lastly, with **CTRL** held down select the donor mesh.
* Press **CTRL + L**
  * Select "Transfer mesh data"
  * Then, select "Vertex Groups"
  * In the bottom left there will be small box saying "Transfer Mesh Data", open it and set these settings:

<figure><img src="../../../../.gitbook/assets/transfer_mesh_data_settings.png" alt=""><figcaption></figcaption></figure>

* Keep your submeshes selected and press N, then click on "CP77 Modding" tab and go to the Modeling tab. Click "Delete unused vertex groups".&#x20;
  * You should see a pop-up telling you a bunch of unused groups were deleted.
* Let's make sure our piercing meshes are only affected by the maximum number of bones (8).&#x20;
  * Select all your submeshes
  * Open the search (F3 by default) and type in "limit".&#x20;
  * Select "Limit Total Vertex Groups" and in the pop-up in the left bottom, set the value to 8.

Great, that's it!

#### Shape keys

After you have completed the vertex group transfer, you will need to fix the shape keys. Shape keys correspond to the options in character creator. This can be a very long and tiring process if you have many submeshes. You can do it though, I believe in you <3

* Set a shape key on the face mesh to a value of 1.0, this will show you where your piercing sits on the face.
* Check all your piercing submeshes and if their placement needs adjustment on the active shape key.
* If yes, select the badly placed piercing, find the matching shape key to the face, select it and enter edit mode. Make your adjustments here to it's placing.
* Repeat for all submeshes and all shape keys.

<details>

<summary>Isn't there a faster way to make the shape keys match?</summary>

Technically yes, there are add-ons to transfer shape keys. However most tools will just mess up the model since piercings are supposed to be static, not stretched. You then need to manually go over every submesh, reset each shape key to basis and then reposition it to the correct spot.&#x20;

This adds a lot of extra work and time, when you could just manually do it right the first time.

</details>

#### Re-using the same models across genders (or custom faces)

Import the face `.morphtarget` to get access to the face shape keys.

Duplicate your piercing submeshes by having them selected and then pressing Shift + D, immediately right click after to not move the meshes around.

Keep your duplicates selected and then go to the cyberpunk add-ons panel by pressing N and going to CP77 Modding. Select "Change Armature Target" (make sure you tick the reparent to the armature check box) to transfer the submeshes to the new face morphtarget armature.

If you are doing a PWA to PMA transfer, go to the data tab (green triangle) and delete shape keys `h211_eyes`, `h212_nose`, `h213_mouth`, `h214_jaw` and `h215_ear` (why? Masc V has 1 less facial options than Fem V). If you're doing PMA to PWA, then add those shape keys instead.

Reposition the piercings to be in correct positions on the new face.

Then, repeat the steps for [#shape-keys](ccxl-piercings.md#shape-keys "mention").

### Step 3.2: Exporting and importing from Blender

After you are done with all your models, replace the template `.mesh` and `.morphtarget` following these steps:

* From [Blender](https://www.blender.org/), export into the `.mesh` and `.morphtarget` files you exported from Wolvenkit.
* Import into Wolvenkit **first** the `.mesh`.
* Then import the `.morphtarget`. This order is **important!**

Repeat for the other gender.

{% hint style="info" %}
If you also have support for a **custom head** like EKT, you will just make a new WolvenKit project with just the .morphtarget file from your mod, export it and export from Blender the custom head piercings over that. Import normally to WolvenKit.&#x20;

When packaging make sure your override mod will load above the main mod file following ASCII sorted file naming. Users will also require the main mod file.
{% endhint %}

### Step 3.3: Adjusting the submesh count

We'll need to fix the submesh count in the meshes if you added or removed any submeshes from the template file. This is very easy thanks to Wolvenkit's nifty help functions.

* Open the `.mesh` file.
* Click on "Clean up" in the top bar of the mesh file.
* Select "Adjust submesh counts"



<figure><img src="../../../../.gitbook/assets/cleanup-adjust-submesh-counts.png" alt=""><figcaption></figcaption></figure>

* Save the file.&#x20;
* Repeat for the other `.mesh` file.

That's it!



***

## Step 4: The .app file

Next convert the `.app` file to `.json` by right clicking on it and selecting "Convert to JSON".

<figure><img src="../../../../.gitbook/assets/ccxl_eyelashes_json.png" alt=""><figcaption><p>Example image</p></figcaption></figure>

The **.json** file will appear in your raw folder.

1. Open your **.json** file in a code editor such as [Visual Studio Code](https://code.visualstudio.com/) or [Notepad++](https://notepad-plus-plus.org/downloads/) and press **CTRL+F.**
2. Select the Replace option.
3. Enter into the find field: `moddername_modname`\
   and into the replace field: your actual modder name and mod name in the same format, e.g. `icxrus_reallycoolpiercing`.
4. Select "Replace all".
5. Save your file and go back to Wolvenkit.
6. Right click on the **.json** in the raw folder and select "Convert from JSON".

Repeat for the other `.app` file.

***

## Step 5: The .inkcharcustomization file

This file is how we tell ArchiveXL what we want to add and to what switcher.

Convert the **.inkcharcustomization** file to **.json** using "Convert to JSON" just like in the previous section. The **.json** file will appear in your raw folder.

1. Open your **.json** file in a code editor such as Visual Studio Code or Notepad++ and press **CTRL+F.**
2. Select the Replace option.
3. Enter into the find field: `moddername_modname`\
   and into the replace field your actual modder name and mod name in the same format, e.g. `icxrus_reallycoolpiercing`.
4. Select "Replace all".
5. Save your file and go back to Wolvenkit.
6. Right click on the **.json** in the raw folder and select "Convert from JSON".

Repeat for the other `.inkcharcustomization` file.

***

## Step 6: More Piercing Options and Using Chunkmasks

If you wanted to add more than 1 new option, in this section we're gonna go over what we need to change to do that. If you're only adding one option, you can skip this step.

### Step 6.1: Preparing the .app files

Since we added all our piercing variations as submeshes, it will be very easy to add more options.

* Duplicate the `.app` files for as many separate options as you want to add (remember to duplicate the same amount for the other gender).
  * Rename the original files and new copies to be something that reflects the options e.g. `moddername_modname_pwa_snakebites.app`. Remember to check the "Update in files?" option for the original `.app` file.
* Open the original `.app` file. Open the dropdowns until you are at this view and select the chunkMask option:

<figure><img src="../../../../.gitbook/assets/wheretofindchunkmask.png" alt=""><figcaption></figcaption></figure>

* On the right side of the view, you're going to see a bunch of numbers separated by commas. Click it to open the chunkMask drop down.

<figure><img src="../../../../.gitbook/assets/chunkmaskdropdown.png" alt=""><figcaption></figcaption></figure>

Each number corresponds to a submesh, so 0 is `submesh_00_LOD_1`, 1 is `submesh_01_LOD_1` and so on. You can reference your submesh order and what each submesh contains in your Blender project.

To hide a submesh, just untick the box. Do this for all the submeshes you do not want to be visible in your current option. To learn more about chunkmasks, see [#chunkmasks-partially-hiding-meshes](../../../files-and-what-they-do/file-formats/3d-objects-.mesh-files/submeshes-materials-and-chunks.md#chunkmasks-partially-hiding-meshes "mention")

Repeat the **chunkMask** selection for each of the other color appearances in this file.

<details>

<summary>Quickly applying the chunkMask value to other color appearances</summary>

Take note of the **chunkMask** hash value on the right (not the drop down). Copy this value to apply to the other appearances.

* Close your `.app` without saving it
* Convert it to `.json` like in Step 4
* Find the first mention of **chunkMask** and select the number value (do not highlight the " surrounding it)

<figure><img src="../../../../.gitbook/assets/chunkmask-in-text-editor.png" alt=""><figcaption><p>chunkMask value highlighted in Notepad++</p></figcaption></figure>

* Press **CTRL + F** while it is selected
* Select replace and enter the value you copied before into the replace field (find field should be auto filled from your selection)
* Click "Replace All"
* Repeat for the other gender file.

{% hint style="warning" %}
You should see 32 occurances being replaced per file. If you get more than that, you're accidentally replacing other data!

In this case set **"Match whole word only"** on, and if required copy the entire `"chunkMask": "1234567890",` line to the find field and into the replace field put `"chunkMask": "yourmasknumberhere",`
{% endhint %}

</details>

Remember to regenerate the **CRUID** for each appearance. You can do this quickly by selecting the appearances drop down in the `.app` and clicking at the top `Appearances -> Generate CRUIDs in selection`:

<figure><img src="../../../../.gitbook/assets/appearances_dropdown.png" alt=""><figcaption><p>Did you know Wolvenkit has themes on 10.0+?  O.o</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/generate-cruids-in-all.png" alt=""><figcaption></figcaption></figure>

Repeat this for each `.app` copy you made, changing the ticked numbers in the **chunkMask** to create your different options.

{% hint style="info" %}
If we did all this without using submeshes, you would also need to duplicate the .mesh and .morphtarget files for each option. That can be a lot of files to keep track of!
{% endhint %}

### Step 6.2: Preparing the .inkcharcustomization files

We will need to tell the game we want more than 1 definition.

Open the `.inkcharcustomization` file and do the following:

* Open the **headCustomizationOptions** drop down.&#x20;
* Select the first definition of **gameuiAppearanceInfo** and right click. Then select "Copy from Array/Buffer". Right click again and select "Paste into Array/Buffer".
  * Do this for as many times as you have`.app` files.
* For each new **gameuiAppearanceInfo**:&#x20;
  * Change the `name` value to be an unique name for the option. For example, `moddername_modname_snakebites`.&#x20;
  * Change the `resource` value to be the corresponding `.app`. You can get the relative path by right clicking the `.app` file in your project Explorer and selecting "Copy relative path to game file". Paste this into the `resource` field.
* Next, go to the **gameuiSwitcherInfo**. Open the **options** drop down.
  * Open the first option drop down. Add a suffix to the **localizedName** value, for example `UI-Customization-moddername_modname_snakebites` to make it distinct. Do **not** touch the `UI-Customization-` part.
  * Next click on the **gameuiSwitcherOption** so it is selected. Right click it and select "Copy from Array/Buffer". Right click again and select "Paste into Array/Buffer".
  * Repeat for as many options as you need.
  * For each of these new options, change the **localizedName** to be unique like before. Do **not** touch the `UI-Customization-` part. And make sure the **names** drop down value matches to a **gameuiAppearanceInfo** name value.
* Finally, add all the **gameuiAppearanceInfo** name values to the **headGroups** drop down like shown in the picture:

<figure><img src="../../../../.gitbook/assets/piercingsheadgroups.png" alt=""><figcaption></figcaption></figure>

In the end the **.inkcharcustomization** file should look something like this (obviously just with your options):

<figure><img src="../../../../.gitbook/assets/piercingsinkccmultipleoptions.png" alt=""><figcaption></figcaption></figure>

Repeat the steps for the other **.inkcharcustomization** file.

***

## Step 7: Localization

Open the **en\_us.json** file by double clicking on it. This is not like the JSON files we used in the .app and .inkcc find\&replace method, so don't confuse the 2 despite them using the "same" format.

Expand the options so it looks like this:

<figure><img src="../../../../.gitbook/assets/localization-ccxl-piercings.png" alt=""><figcaption></figcaption></figure>

Here the important value is the **secondaryKey**, it must be unique. This links directly to your .inkcc and tells ArchiveXL what localization you want to use.

<details>

<summary>I only have 1 option</summary>

Remember how we replaced `moddername_modname` with the search and replace for the .inkcc file? Remember what you replaced with exactly, and change the `moddername_modname` to be the same. Do **not** touch the `UI-Customization-` part.

Next you can change the **femaleVariant** and **maleVariant** to be what you want to call your piercing mod in the character customization. This text will be what you see there.

Save the file and skip the rest of this step.

</details>

Now we will need to add all our piercing variants here. Each **localizationPersistenceOnScreenEntry** points to one option. The tutorial has provided you with one ready localization option. Change the **secondaryKey** to match what you put as the **localizedName** in your `.inkcharcustomization` file. Do **not** touch the `UI-Customization-` part.

Next you can change the **femaleVariant** and **maleVariant** to be what you want to call your piercing mod in the character customization. This text will be what you see there. **Note:** If you leave **maleVariant** empty, the game will automatically use the **femaleVariant**.

Now, click the **localizationPersistenceOnScreenEntry** and select "Copy from Array/Buffer". Right click again and select "Paste into Array/Buffer". Repeat this for all your options and change the **secondaryKey** to match all the **localizedName** options in your `.inkcharcustomization` file.

Change the **femaleVariant** and **maleVariant** to be what you want to call your piercing options in each **localizationPersistenceOnScreenEntry**. Do **not** touch the `UI-Customization-` part.

Save the file.

***

## Step 8: The .xl file

Last check before we are done, ensure all the paths in the .xl file are exactly as they are in your project explorer. If they are not, the mod will not work.

If a path is mismatched, you can grab the correct path by right clicking the file and selecting "Copy relative path to game file".

Save the file after any changes.

***

## Step 9: Install the mod

You're done! Now you can install the mod and see if everything works. If something isn't working, recheck all the steps and the [#troubleshooting](ccxl-piercings.md#troubleshooting "mention") section.

***

## Troubleshooting

##### The materials look weird

* You probably need to fix the UVs on your submeshes. Check the information at [uv-mapping-texturing-a-3d-object.md](../../../materials/uv-mapping-texturing-a-3d-object.md "mention") to learn about UV mapping.

##### The piercings are not moving correctly on the face or are floating without following the character

* Check your shape keys are correct
* Adjust weight painting and vertex groups if necessary
* Get the vanilla head morphtarget fresh from wolvenkit and reparent the piercing submeshes under that, then reimport the piercings to wolvenkit

##### The names of the options are not what I put in the localization file

* Check your **localizedName** field in the .inkcc file matches the **secondaryKey** in your localization file

##### I'm not seeing my piercing option(s) in the piercing switcher

* Check your .xl file and that all the paths in there match the relative paths in your project
* Run file validation on the entire project in Wolvenkit
* Check the ArchiveXL log for any errors pertaining to your mod
* Check the inkcc file and compare it against the template file



If your issue is not covered here, or you need help understanding the tutorial, ping (or DM) me `@.icxrus` on the [Cyberpunk 2077 Modding Server](https://discord.gg/redmodding) on Discord.
