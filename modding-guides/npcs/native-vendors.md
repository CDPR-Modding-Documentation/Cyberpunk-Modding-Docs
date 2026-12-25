---
description: >-
  How to add a working vendor to the world, with their own shop, spoken lines
  and map marker, without a vendor framework.
---

# Custom Vendors (No Framework)

### Summary

**Published: 25/12/2026 by** <a href="https://discord.com/users/124447344279158784" target="_blank">@Spuddeh</a>

**Last documented update: 25/12/2026 by** <a href="https://discord.com/users/124447344279158784" target="_blank">@Spuddeh</a>

This guide shows you two ways to make a complete vendor: with a WolvenKit script, or by hand. They stand where you choose, show a trade prompt, speak, and open the game's own shop screen. They buy, sell, restock and have a map marker.

It uses the same method the base game uses for its own shops, so there is no vendor framework to install. The example is a woman selling fruit, with the id `yourname_fruit_stand`.

It does not cover ripperdocs, because their cyberware screen and chair need more than this guide builds.

To only add items to a shop that already exists, see [Changing vendor inventory](../../for-mod-creators-theory/core-mods-explained/tweakxl/tweakxl-changing-game-records/changing-vendor-inventory.md).

### Choose how to make it

|                   | Option 1: Use the script                 | Option 2: Build it by hand                                                   |
| ----------------- | ---------------------------------------- | ---------------------------------------------------------------------------- |
| **What you do**   | Fill in one block of settings and run it | Make every file yourself, in nine steps                                      |
| **World Builder** | Not needed                               | Needed                                                                       |
| **Choose it if**  | You want a working vendor quickly        | You want to learn how vendors work, or need something the script does not do |

Both make the same kind of vendor. If you would rather use a framework, see [VendorsXL: Custom Vendors](vendorsxl.md).

### Option 1: Use the script

The **Native Vendor Kit** is a WolvenKit script that writes every file a vendor needs. You need WolvenKit 10 or newer, a [WolvenKit project](https://wiki.redmodding.org/wolvenkit/wolvenkit-app/usage/wolvenkit-projects), and Cyber Engine Tweaks to read a position in game.

<a href="https://github.com/spuddeh/cp2077-native-vendor-kit" target="_blank">**Get the Native Vendor Kit on GitHub**</a>

1. Open <a href="https://github.com/spuddeh/cp2077-native-vendor-kit/blob/main/make_vendor.wscript" target="_blank">`make_vendor.wscript`</a> and copy all of it. In WolvenKit, open your project, then **Tools > Script Manager**. Make a new script named `make_vendor` and paste it in.
2. In game, stand where the vendor should stand and face the way they should face. Paste this into the Cyber Engine Tweaks console:

{% code title="Cyber Engine Tweaks console" overflow="wrap" %}
```lua
local v = GetPlayer() local p = v:GetWorldPosition() print(string.format("position: { x: %.3f, y: %.3f, z: %.3f, yaw: %.1f },", p.x, p.y, p.z, v:GetWorldYaw()))
```
{% endcode %}

3. Fill in the settings at the top of the script. Paste the line from the console over `position`, and give `id` a name that starts with your own. The kit's page explains <a href="https://github.com/spuddeh/cp2077-native-vendor-kit#settings" target="_blank">every setting</a>, and has <a href="https://github.com/spuddeh/cp2077-native-vendor-kit/blob/main/LINES.md" target="_blank">60 spoken lines</a> to choose from.
4. Run the script. The log ends with `files written`. If it lists errors instead, nothing was written, so fix those lines and run it again.
5. Choose **Build > Install**, then load a save and walk up to your vendor. With Mod Organizer 2, choose **Build > Create Zip** and install that zip instead.

Players need game version 2.5 or newer, ArchiveXL and TweakXL. They also need redscript if the map marker has your own title or description.

The kit also comes with a finished example vendor. She stands in the Juice Bar, so she needs the Juice mod as well.

### Option 2: Build it by hand

**The rest of this page is for building by hand.** If you used the script, you can stop here. **Common mistakes** and **Notes and limits** at the end can still help if something looks wrong.

### Requirements

* **World Builder** **(**<a href="https://github.com/justarandomguyintheinternet/CP77_entSpawner/releases/latest" target="_blank">**GitHub**</a>**|**<a href="https://www.nexusmods.com/cyberpunk2077/mods/20660" target="_blank">**Nexus**</a>**)** - 2.0.0 or newer
* **WolvenKit (**<a href="https://github.com/WolvenKit/WolvenKit/releases" target="_blank">**GitHub**</a>**|**<a href="https://www.nexusmods.com/cyberpunk2077/mods/2201" target="_blank">**Nexus**</a>**)** - 10.0.0 or newer
* [**ArchiveXL**](https://wiki.redmodding.org/cyberpunk-2077-modding/for-mod-creators-theory/core-mods-explained/archivexl) **(**<a href="https://github.com/psiberx/cp2077-archive-xl/releases" target="_blank">**GitHub**</a>**|**<a href="https://www.nexusmods.com/cyberpunk2077/mods/4198" target="_blank">**Nexus**</a>**)**
* [**TweakXL**](https://wiki.redmodding.org/cyberpunk-2077-modding/for-mod-creators-theory/core-mods-explained/tweakxl) **(**<a href="https://github.com/psiberx/cp2077-tweak-xl/releases" target="_blank">**GitHub**</a>**|**<a href="https://www.nexusmods.com/cyberpunk2077/mods/4197" target="_blank">**Nexus**</a>**)**
* **redscript** **(**<a href="https://github.com/jac3km4/redscript/releases" target="_blank">**GitHub**</a>**|**<a href="https://www.nexusmods.com/cyberpunk2077/mods/1511" target="_blank">**Nexus**</a>**)** - only for your own words on the map marker (step 7)
* A [WolvenKit Project](https://wiki.redmodding.org/wolvenkit/wolvenkit-app/usage/wolvenkit-projects)
* Knowledge of adding world objects with World Builder and merging them via ArchiveXL

Players need game version 2.5 or newer, ArchiveXL and TweakXL, plus redscript if you follow step 7.

### How it works

A vendor is a **person**, a **shop** and a **conversation**. The other files put them in the world.

```mermaid
flowchart LR
    A["Starter<br/>.questphase"] -->|starts| B["Conversation<br/>.scene"]
    A -->|turns on| C["Map marker<br/>.journal"]
    B -->|opens| D["Shop<br/>.yaml"]
```

| Step | What you make             | Its job                                            |
| ---- | ------------------------- | -------------------------------------------------- |
| 1    | `.yaml` tweak             | The person and the shop                            |
| 2    | `.json` text file         | The words players see                              |
| 3    | World Builder export      | Where the vendor stands, and where the marker sits |
| 4    | `.scene`                  | The prompt, the spoken lines, and opening the shop |
| 5    | `.journal`                | The map marker                                     |
| 6    | `.questphase`             | Starts the scene and turns the marker on           |
| 7    | `.reds` script (optional) | Your own words on the marker                       |
| 8    | `.xl`                     | Tells ArchiveXL to load it all                     |

### Before you start

#### Choose your names

Every file refers to the others by name, so one typo breaks the vendor with no error message. Choose an id that starts with your own name, then use these names everywhere:

| Name                   | Example                                 |
| ---------------------- | --------------------------------------- |
| Id                     | `yourname_fruit_stand`                  |
| Person                 | `Character.yourname_fruit_stand`        |
| Shop                   | `Vendors.yourname_fruit_stand`          |
| Start of each text key | `yourname-fruit-stand`                  |
| Community              | `$/mod/#yourname_fruit_stand_community` |
| Entry in the community | `vendor`                                |
| Spot they stand on     | `$/mod/#yourname_fruit_stand_spot`      |
| Map marker position    | `$/mod/#yourname_fruit_stand_pin`       |

**Everything in this guide uses the example's names, so put your own in as you go.** Replace `yourname_fruit_stand` with your id wherever you see it: in file and folder names, in the files you copy, and in World Builder. Replace `yourname-fruit-stand` with the same id written with hyphens.

{% hint style="warning" %}
**Never change the id after release.** Players would get a new vendor with new stock.
{% endhint %}

#### Know the three project folders

WolvenKit's Project Explorer shows your project as three folders:

| Folder        | What goes in it                                                        |
| ------------- | ---------------------------------------------------------------------- |
| **resources** | Files you type yourself: the `.yaml`, the `.reds` and the second `.xl` |
| **raw**       | The JSON you copy from this guide                                      |
| **archive**   | Finished game files. Converted JSON ends up here.                      |

#### Turn JSON into a game file

Steps 2, 4, 5 and 6 each give you JSON to copy, and the path of the game file to make from it. For example, step 2 asks for `yourname_fruit_stand\localization\en-us.json`. To make that file:

1. In WolvenKit's Project Explorer, open the **raw** folder. Inside it, make a folder named after your id, such as `yourname_fruit_stand`, and inside that, one named `localization`.
2. In the `localization` folder, make a text file named `en-us.json.json` and paste the JSON into it. The name is always the game file's name with `.json` added to the end, so `map_pin.journal` is saved as `map_pin.journal.json`.
3. Put your own names into the JSON. In JSON, a path has every `\` written twice.
4. Right-click the file and choose **Convert from JSON**. The game file appears in the **archive** folder. Right-clicking a folder instead converts every file inside it.

<figure><img src="../../.gitbook/assets/native vendors - 01 - convert from json.png" alt="Project Explorer with the raw folder open, right-click menu on map_pin.journal.json showing Convert from JSON"><figcaption><p><em>Converting a JSON file</em></p></figcaption></figure>

### Build your vendor

{% stepper %}
{% step %}
### 1. Write the person and the shop

In your project's **resources** folder, make `r6\tweaks\yourname_fruit_stand\yourname_fruit_stand.yaml`:

{% code title="resources\r6\tweaks\yourname_fruit_stand\yourname_fruit_stand.yaml" %}
```yaml
# Who the vendor is. The base is a vanilla shopkeeper: friendly, and never flees or fights.
Character.yourname_fruit_stand:
  $base: Character.wat_kab_junkshop_01
  entityTemplatePath: base\characters\entities\service\service__vendor_wa.ent
  appearanceName: vendors_wa_vendor_wa_01
  affiliation: Factions.Civilian
  displayName: LocKey#yourname-fruit-stand-name
  fullDisplayName: LocKey#yourname-fruit-stand-name
  vendorID: Vendors.yourname_fruit_stand

# What the shop is and what it sells.
Vendors.yourname_fruit_stand:
  $base: Vendors.Foodshop
  vendorType: VendorType.Food
  localizedName: LocKey#yourname-fruit-stand-name
  inGameTimeToRestock: 86400
  itemStock:
    - $type: gamedataVendorItem_Record
      item: Items.money
      quantity:
        - $type: gamedataConstantStatModifier_Record
          modifierType: Additive
          statType: BaseStats.Quantity
          value: 5000
    - $type: gamedataVendorItem_Record
      item: Items.GoodQualityFood1
      quantity:
        - $type: gamedataConstantStatModifier_Record
          modifierType: Additive
          statType: BaseStats.Quantity
          value: 10
    - $type: gamedataVendorItem_Record
      item: Items.GoodQualityDrink3
      quantity:
        - $type: gamedataConstantStatModifier_Record
          modifierType: Additive
          statType: BaseStats.Quantity
          value: 5
    - $type: gamedataVendorItem_Record
      item: Items.LowQualityFood21
      quantity:
        - $type: gamedataRandomStatModifier_Record
          modifierType: Additive
          statType: BaseStats.Quantity
          min: 3
          max: 8
```
{% endcode %}

#### 1a. The person

* `$base` copies a vanilla shopkeeper, who never fights or runs away.
* `entityTemplatePath` is the body. The game's own shopkeepers are `service__vendor_wa.ent` (woman) and `service__vendor_ma.ent` (man), both in `base\characters\entities\service`.
* `appearanceName` is one look from that body. Open the `.ent` in WolvenKit, expand its `appearances` list and copy the `name` of the one you want. Each entry has its own `appearanceName` field too, and that is not the one to copy.
* `affiliation` is the faction the scanner shows, such as `Factions.Animals`, `Factions.TheMox` or `Factions.Zetatech`. Search for `Factions.` in WolvenKit's **Tweak Browser** to see them all.
* `vendorID` is what makes this person a shopkeeper.
* To use a character of your own, make them with the wiki's [custom NPC guide](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/npcs/npv-v-as-custom-npc), then put their `.ent` and appearance here.

<figure><img src="../../.gitbook/assets/native vendors - 02 - body appearances.png" alt="WolvenKit with service__vendor_wa.ent open and its appearances list expanded"><figcaption><p><em>A body's looks, by name</em></p></figcaption></figure>

#### 1b. The shop

| Field                 | What to put                                                                                                                                                                             |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vendorType`          | `Armorsmith`, `Clothing`, `Food`, `Gunsmith`, `Junk`, `Kiosk`, `Market`, `Medical` or `TechJunk`, after `VendorType.`.                                                                  |
| `inGameTimeToRestock` | Seconds of game time. `86400` is one day.                                                                                                                                               |
| `Items.money`         | The eddies the vendor has to spend.                                                                                                                                                     |
| `itemStock`           | One block per item. `gamedataConstantStatModifier_Record` with `value` is an exact number. `gamedataRandomStatModifier_Record` with `min` and `max` rolls a new number at each restock. |

{% hint style="warning" %}
**A shop with no `vendorType` opens empty.** There is no error message.
{% endhint %}

**Finding item ids.** Search for `Items.` in WolvenKit's **Tweak Browser**, or use one of the lists on the wiki's [Equipment Databases](https://wiki.redmodding.org/cyberpunk-2077-modding/for-mod-creators-theory/references-lists-and-overviews/equipment/equipment-databases) page. Items added by a mod work too, but players then need that mod.

**Selling what an existing shop sells.** Put that shop after `$base` in place of `Vendors.Foodshop`, and delete `itemStock` with everything under it. Your vendor then has that shop's items and money. The wiki lists every [vendor id](https://wiki.redmodding.org/cyberpunk-2077-modding/for-mod-creators-theory/references-lists-and-overviews/cheat-sheet-tweak-ids/cheat-sheet-vendor-ids):

```yaml
Vendors.yourname_fruit_stand:
  $base: Vendors.wbr_hil_clothingshop_01
  vendorType: VendorType.Clothing
  localizedName: LocKey#yourname-fruit-stand-name
  inGameTimeToRestock: 86400
```

For a shop that sells but never buys, add this line to the shop:

```yaml
  customerInverseFilterTags: [NoSell]
```

Taking away the vendor's money is not enough, because they can spend what V has just paid them.

{% hint style="success" %}
**Checkpoint:** `yourname_fruit_stand.yaml` is in `resources\r6\tweaks\yourname_fruit_stand`.
{% endhint %}
{% endstep %}

{% step %}
### 2. Write the words

Make `yourname_fruit_stand\localization\en-us.json` from this JSON:

<details>

<summary>en-us.json</summary>

{% code title="raw\yourname_fruit_stand\localization\en-us.json.json" %}
```json
{
  "Header": {
    "WolvenKitVersion": "10.0.0",
    "WKitJsonVersion": "0.0.9",
    "GameVersion": 2500,
    "DataType": "CR2W"
  },
  "Data": {
    "Version": 195,
    "BuildVersion": 0,
    "RootChunk": {
      "$type": "JsonResource",
      "root": {
        "HandleId": "0",
        "Data": {
          "$type": "localizationPersistenceOnScreenEntries",
          "entries": [
            {
              "$type": "localizationPersistenceOnScreenEntry",
              "femaleVariant": "Fruit Stand",
              "maleVariant": "",
              "primaryKey": "0",
              "secondaryKey": "yourname-fruit-stand-name"
            },
            {
              "$type": "localizationPersistenceOnScreenEntry",
              "femaleVariant": "Juice Bar Fruit Stand",
              "maleVariant": "",
              "primaryKey": "0",
              "secondaryKey": "yourname-fruit-stand-marker-title"
            },
            {
              "$type": "localizationPersistenceOnScreenEntry",
              "femaleVariant": "Fresh fruit, sold at the front counter.",
              "maleVariant": "",
              "primaryKey": "0",
              "secondaryKey": "yourname-fruit-stand-marker-description"
            }
          ]
        }
      }
    },
    "EmbeddedFiles": []
  }
}
```
{% endcode %}

</details>

Each `secondaryKey` is a name you make up, and `femaleVariant` is the text. The `.yaml` uses the first key as `LocKey#yourname-fruit-stand-name`. The two `marker` entries are for step 7, so delete them if you skip it.

{% hint style="success" %}
**Checkpoint:** `en-us.json` is in `archive\yourname_fruit_stand\localization`.
{% endhint %}
{% endstep %}

{% step %}
### 3. Place them in the world

This part is done in game with World Builder. The wiki explains [AI spots](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/world-editing/ai-and-npcs/placing-aispot-nodes), [communities](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/world-editing/ai-and-npcs/creating-communities) and [exporting](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/world-editing/object-spawner/exporting-from-object-spawner) in more detail.

You need two groups, because the map marker must stay loaded wherever V is.

#### 3a. The vendor

Put step 1 into the game first, so World Builder can show your own vendor on the spot:

{% tabs %}
{% tab title="Mod Organizer 2" %}
In WolvenKit, choose **Build > Create Zip**, then install that zip in MO2. Do not use **Install**, because it writes to the game folder.
{% endtab %}

{% tab title="No mod manager" %}
In WolvenKit, choose **Build > Install**.
{% endtab %}
{% endtabs %}

Then start the game. The vendor's name will not show until step 8.

**Place the spot**

1. Spawn an **AI > AI Spot** where the vendor should stand.
2. Pick a workspot from `base\workspots\common\ground`. `generic__` files fit normal bodies, and `big__` files fit big ones. `generic__stand_ground__stand_around__01` is a good start.
3. Turn the spot to face the customer, and leave **Is Infinite** ticked.
4. Open **World Node** and set its **Node Ref** to `$/mod/#yourname_fruit_stand_spot`.

**Preview your vendor on it**

1. Open the spot's **Previewing Options**.
2. Under **NPC Record**, type `Character.yourname_fruit_stand` and choose **Use custom**. A new vendor is not in the list.
3. Set **NPC Appearance** to the look you used in the `.yaml`. Do this after the record, because changing the record resets it.

A red triangle that says "Unsupported rig for this record" is normal for a new vendor. The preview still works.

<figure><img src="../../.gitbook/assets/native vendors - 03 - ai spot preview.png" alt="World Builder AI Spot with Previewing Options open, NPC Record and NPC Appearance set to the vendor"><figcaption><p><em>The vendor previewed on the AI Spot</em></p></figcaption></figure>

**Make the community**

1. Spawn an **AI > Community - Streamable** in the same place. Leave **Area Type** on **Streamable**.
2. Set **CommunityID (NodeRef)** to `$/mod/#yourname_fruit_stand_community`.
3. In the **Spawned** tab, select the AI Spot and the community, then press **Ctrl+G** to put them in one group.

**Add the spot to the community**

1. Select only the AI Spot and press **Add To Community**.
2. Choose your community. If it is not in the list, the two are not in the same group.
3. Choose `+ [Entry]`, `+ [Phase]` and `+ [Period]`.
4. Leave **Marking** empty and **Link Type** on **NodeRef**.
5. Press **Add To Community**.

<figure><img src="../../.gitbook/assets/native vendors - 04 - add to community.png" alt="The Add To Community popup with the community, + [Entry], + [Phase] and + [Period] chosen"><figcaption><p><em>Filling in the community from the spot</em></p></figcaption></figure>

**Check the community**

1. Select the community. Rename its entry from `entry_1` to `vendor`.
2. Rename its phase from `phase_1` to `default`.
3. Check the rest against this table:

| Field            | Value                                                           |
| ---------------- | --------------------------------------------------------------- |
| Character record | `Character.yourname_fruit_stand`                                |
| Active On Start  | Ticked. Press the cog on the entry to see it.                   |
| Appearances      | Your look from the `.yaml`.                                     |
| Hour             | `Day`. With only one period, the vendor is there day and night. |
| Quantity         | `1`                                                             |
| Spot             | `$/mod/#yourname_fruit_stand_spot`                              |

{% hint style="warning" %}
**With an empty Appearances list, nobody spawns.** The button fills it in from **NPC Appearance**, so set that first.
{% endhint %}

<figure><img src="../../.gitbook/assets/native vendors - 05 - finished community.png" alt="The community with its entry renamed to vendor, phase default, one appearance, one Day period"><figcaption><p><em>The finished community</em></p></figcaption></figure>

#### 3b. The map marker

1. Spawn a **Meta > Static Marker** in the same place. Open **World Node** and set its **Node Ref** to `$/mod/#yourname_fruit_stand_pin`. Select it alone and press **Ctrl+G** to give it a group of its own.

#### 3c. Export

1. Save both groups. In the **Projects** tab, find each one under **No Project** and press **Add to Export**. Then open the **Export** tab and set **Project Name** to your id.
2. Set **Sector Category** to **AlwaysLoaded** for the marker group. Use **Interior** or **Exterior** for the vendor group.
3. Press **Full export**. In WolvenKit, choose **File > Import > Import WorldBuilder .json** and pick `yourname_fruit_stand_exported.json`. It is in `bin\x64\plugins\cyber_engine_tweaks\mods\entSpawner\export` in the game folder, or in the same place inside MO2's `overwrite` folder.

<figure><img src="../../.gitbook/assets/native vendors - 06 - export tab.png" alt="World Builder Export tab with both groups listed and the marker group set to AlwaysLoaded"><figcaption><p><em>Two groups, two sector categories</em></p></figcaption></figure>

The import adds the sectors, `yourname_fruit_stand\all.streamingblock` and `yourname_fruit_stand.xl`. One extra sector, ending in `_always_loaded`, holds the list of who the community spawns. Keep it.

{% hint style="info" %}
Remove or hide the World Builder groups in game before testing, or you will see two of everything.
{% endhint %}

{% hint style="success" %}
**Checkpoint:** your project has `yourname_fruit_stand.xl`, `all.streamingblock` and the sectors, including one that ends in `_always_loaded`.
{% endhint %}
{% endstep %}

{% step %}
### 4. Build the conversation

The quickest way to a working scene is to cut down a vanilla one. This uses the Kabuki junk shop, which already shows a prompt, plays V's line and opens a shop. For what other scene and quest nodes do, see [Quest and Scene Node Definitions](../quest/scene-node-definitions.md).

#### 4a. Copy the scene

1. In the Asset Browser, find `base\open_world\vendors\watson\kabuki\wat_kab_junkshop_01\wat_kab_junkshop_01.scene` and add it to your project. A search finds a second file with the same name under `versions\gold`. Do not use that one.
2. Select it in the Project Explorer, press **F2** and change the whole path to `yourname_fruit_stand\quest\trade.scene`. Check that no copy is left at the old path, or your mod will change the vanilla shop too.

#### Working in the scene file

The graph is for nodes and wires. Everything else is in the **scnSceneResource** tab, which shows the whole file as a tree.

* **Follow a path:** `actors` > 0 > `voicetagId` means open `actors`, then its first entry, then `voicetagId`. Lists count from 0, so the second entry is 1.
* **Find a line:** look at its `itemId`. V's line is `1`, and the vendor's is `257`. These are not positions in the list.
* **Delete an entry:** left-click it first, then right-click and choose **Delete Item in Array/Buffer**. Shift-click selects several.
* **Empty a list:** select the list and click the red bin in the right pane twice.
* **Set an id:** `locstringId` and `variantId` open to a field named `ruid`, and `voicetagId` opens to one named `id`. The tree can still show `0` afterwards. The number is saved.
* **No box to type in:** drag the divider to make the right pane wider.

#### 4b. Cut the graph down

1.  Open the scene's graph. Keep these four nodes and delete the rest with right-click > **Destroy Node**. Drag a box around several to delete them together. The number in brackets is the node's id.

    | Node | Shown as  | What it does           |
    | ---- | --------- | ---------------------- |
    | 4    | Start     | Where the scene begins |
    | 5    | Choice    | Shows the prompt       |
    | 6    | Section   | Plays the lines        |
    | 8    | UIManager | Opens the shop screen  |
2. Connect them in a loop: **4 > 5 > 6 > 8 > 5**. The wires from 6 to 8 and from 8 to 5 are already there, so draw 4 to 5 and 5 to 6. Leave from the first output of node 5, and enter node 8 through **In**, not `CutDestination`. The way back from 8 to 5 is what lets V trade again.
3. In node 5, delete the second entry in `options`. It is the "Who are you?" question.
4. In node 6, open `events`. Delete everything except the two `scnDialogLineEvent` entries whose `screenplayLineId` is `1` (V) and `257` (the vendor). In the list, they are the entries numbered 1 and 2.

<figure><img src="../../.gitbook/assets/native vendors - 07 - scene graph.png" alt="The scene graph with only four nodes left, wired 4 > 5 > 6 > 8 > 5"><figcaption><p><em>The whole conversation</em></p></figcaption></figure>

#### 4c. Point it at your vendor

1.  The community and its entry are named in three places. Set all three:

    | Where                                                       | Field             | Value                                   |
    | ----------------------------------------------------------- | ----------------- | --------------------------------------- |
    | `actors` > 0                                                | `acquisitionPlan` | `community`                             |
    | `actors` > 0 > `communityParams`                            | `entryName`       | `vendor`                                |
    |                                                             | `reference`       | `$/mod/#yourname_fruit_stand_community` |
    | `debugSymbols` > `performersDebugSymbols` > 0 > `entityRef` | `names` > 0       | `vendor`                                |
    |                                                             | `reference`       | `$/mod/#yourname_fruit_stand_community` |
    | Node 8 > `questNode` > `type` > `objectRef`                 | `names` > 0       | `vendor`                                |
    |                                                             | `reference`       | `$/mod/#yourname_fruit_stand_community` |
2. In `actors` > 0 > `spawnSetParams`, clear `entryName` and `reference`. They still name the junk shop.
3. In node 8 > `questNode` > `type`, set `vendorId` to `Vendors.yourname_fruit_stand`.
4. In `entryPoints` > 0, set `name` to `start`.

#### 4d. Clear out what is left

1. Empty these lists. They belong to the nodes you deleted:
   * `workspots` and `workspotInstances`
   * `actors` > 0 > `bodyCinematicAnimSets`
   * `resouresReferences` > `cinematicAnimNames` and `cinematicAnimSets` (the game spells it `resoures`)
   * `debugSymbols` > `sceneEventsDebugSymbols`, `sceneNodesDebugSymbols` and `workspotsDebugSymbols`
2. In `notablePoints`, delete the entry for node 100 if it is still there.
3. In `screenplayStore`, keep only the lines whose `itemId` is `1` or `257`, and the option whose `itemId` is `2`.

{% hint style="danger" %}
**Keep `lipsyncAnimSets`, `performersDebugSymbols` and every `voicetagId`.** Without them, the game crashes when V speaks.
{% endhint %}

<figure><img src="../../.gitbook/assets/native vendors - 08 - scene actor.png" alt="The scene property tree with actors > 0 open, showing acquisitionPlan and communityParams"><figcaption><p><em>The first of the three places</em></p></figcaption></figure>

#### 4e. Choose what V says

**For a vendor who does not answer,** delete the line whose `itemId` is `257` and its event, and skip 4f.

**For nobody speaking,** do the same, then delete node 6 as well, connect node 5 straight to node 8, and go to 4h.

Pick one of these recorded lines. For more, the script's kit has a <a href="https://github.com/spuddeh/cp2077-native-vendor-kit/blob/main/LINES.md" target="_blank">list of 60 lines</a>, with the id and scene of each one. It does not list animations or durations, so follow 4i to look those up.

| Line                          | Id                    | Animation          | Duration |
| ----------------------------- | --------------------- | ------------------ | -------- |
| What do you sell?             | `1783753881832673284` | `18C12AB46D5C5004` | `764`    |
| Show me what you got.         | `5098784720208949248` | `46C285B0423E7000` | `1990`   |
| Mind if I browse?             | `5101694484215656448` | `46CCDC1A7C3E7000` | `1930`   |
| Got anything tasty and quick? | `1864894420329713668` | `19E16F983B5C5004` | `1845`   |
| What's on the menu?           | `1824275188568436736` | `1951209E5B2E3000` | `1558`   |
| Need some firepower.          | `2019866339292131340` | `1C0801BBDF46B00C` | `1375`   |
| Got any nice threads for me?  | `1914297443753414656` | `1A90F361F95C5000` | `2142`   |
| Wanna stock up on some meds.  | `1740407374428479488` | `18272B493547A000` | `2283`   |

Then set these in your scene:

| Where                                                       | Field                        | Value                                                |
| ----------------------------------------------------------- | ---------------------------- | ---------------------------------------------------- |
| `screenplayStore` > `lines`, the line whose `itemId` is `1` | `locstringId` > `ruid`       | The id from the table above                          |
|                                                             | `femaleLipsyncAnimationName` | `f_` and the animation, such as `f_19E16F983B5C5004` |
|                                                             | `maleLipsyncAnimationName`   | `m_` and the animation, such as `m_19E16F983B5C5004` |
| Node 6, the event whose `screenplayLineId` is `1`           | `startTime`                  | `0`                                                  |
|                                                             | `duration`                   | The duration                                         |

#### 4f. Choose what the vendor answers

Pick a line with a voice that suits the body. The <a href="https://github.com/spuddeh/cp2077-native-vendor-kit/blob/main/LINES.md" target="_blank">same list</a> has more of these too.

{% tabs %}
{% tab title="Woman's voice" %}
| Line                                                    | Id                    | Animation          | Duration | Voice tag             | Mouth file                                                                                                                                                        |
| ------------------------------------------------------- | --------------------- | ------------------ | -------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Uh-huh. What'll ya have?                                | `1979357078392983552` | `1B7816C69544D000` | `1748`   | `1624173162027037172` | `base\localization\en-us\lipsync\base\open_world\vendors\watson\northside\wat_nid_foodshop_02\wat_nid_foodshop_02\gang_mls_f_05_enus_30.anims`                    |
| I'm sure we can find you something.                     | `1935671435020644364` | `1ADCE2EA1E46B00C` | `2894`   | `1624173162010260900` | `base\localization\en-us\lipsync\base\open_world\vendors\badlands\inland_avenue_se1\bls_ina_se1_gunsmith_02\bls_ina_se1_gunsmith_02\civ_mid_f_38_afam_30.anims`   |
| Look no further. I've got you covered.                  | `1828465168141955072` | `19600361FF46B000` | `2541`   | `1624173162010259824` | `base\localization\en-us\lipsync\base\open_world\vendors\santo_domingo\rancho_coronado\std_rcr_gunsmith_01\std_rcr_gunsmith_01\civ_low_f_107_bra_25.anims`        |
| Of course, welcome back. Feel free, have a look around. | `1974690729720860672` | `1B6782C19E44D000` | `3349`   | `1624173162010260960` | `base\localization\en-us\lipsync\base\open_world\vendors\santo_domingo\rancho_coronado\std_rcr_clothingshop_01\std_rcr_clothingshop_01\civ_mid_f_53_chn_30.anims` |
{% endtab %}

{% tab title="Man's voice" %}
| Line                              | Id                    | Animation          | Duration | Voice tag             | Mouth file                                                                                                                                             |
| --------------------------------- | --------------------- | ------------------ | -------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| What can I get you?               | `1895150164235403264` | `1A4CED088F464000` | `1837`   | `1624173162010260748` | `base\localization\en-us\lipsync\base\open_world\vendors\watson\kabuki\wat_kab_foodshop_04\wat_kab_foodshop_04\civ_low_m_99_jap_30.anims`              |
| Can I get you anything?           | `2239056915969785856` | `1F12BA66EC42C000` | `1530`   | `1624173162027037464` | `base\localization\en-us\lipsync\base\open_world\vendors\heywood\vista_del_rey\hey_rey_foodshop_01\elcoyote_barman_default\gang_val_m_13_mex_40.anims` |
| Sure. Take all the time you need. | `1751768568268140552` | `184F883B48513008` | `2660`   | `1624173162010260272` | `base\localization\en-us\lipsync\base\open_world\vendors\heywood\glen\hey_gle_gunsmith_01\hey_gle_gunsmith_01\civ_low_m_05_enus_40.anims`              |
| Here is what we have.             | `1865123874008223756` | `19E24048145C500C` | `1814`   | `1624173162010260748` | `base\localization\en-us\lipsync\base\open_world\vendors\watson\kabuki\wat_kab_foodshop_04\wat_kab_foodshop_04\civ_low_m_99_jap_30.anims`              |
{% endtab %}
{% endtabs %}

Then set these in your scene:

1. Set the line whose `itemId` is `257` and its event the same way as V's. The one difference is `startTime`: use V's duration plus `200`, which leaves a short pause.
2. Set `actors` > 0 > `voicetagId` > `id` to the voice tag.
3. Set `resouresReferences` > `lipsyncAnimSets` > 0 > `asyncRefLipsyncAnimSet` to the mouth file.
4. Make `yourname_fruit_stand\localization\en-us.lipmap` from this JSON, which moves the vendor's mouth. **It holds the example's values, and putting your id in does not change them.** Set the four fields in the table below it before you convert it:

<details>

<summary>en-us.lipmap</summary>

{% code title="raw\yourname_fruit_stand\localization\en-us.lipmap.json" %}
```json
{
  "Header": {
    "WolvenKitVersion": "10.0.0",
    "WKitJsonVersion": "0.0.9",
    "GameVersion": 2500,
    "DataType": "CR2W"
  },
  "Data": {
    "Version": 195,
    "BuildVersion": 0,
    "RootChunk": {
      "$type": "animLipsyncMapping",
      "languageCodeName": {"$type": "CName", "$storage": "string", "$value": "en-us"},
      "sceneEntries": [
        {
          "$type": "animLipsyncMappingSceneEntry",
          "actorVoiceTags": ["1624173162027037172"],
          "animSets": [
            {
              "DepotPath": {
                "$type": "ResourcePath",
                "$storage": "string",
                "$value": "base\\localization\\en-us\\lipsync\\base\\open_world\\vendors\\watson\\northside\\wat_nid_foodshop_02\\wat_nid_foodshop_02\\gang_mls_f_05_enus_30.anims"
              },
              "Flags": "Soft"
            }
          ]
        }
      ],
      "scenePaths": ["16334636388992445705"],
      "scenePreviewPaths": ["14338123380664030019"]
    },
    "EmbeddedFiles": []
  }
}
```
{% endcode %}

</details>

| Field               | Value                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| `actorVoiceTags`    | The voice tag                                                           |
| `animSets`          | The mouth file                                                          |
| `scenePaths`        | The hash of your scene's path, `yourname_fruit_stand\quest\trade.scene` |
| `scenePreviewPaths` | The hash of the same path ending in `.scenepreview`                     |

To get a hash, open **Tools > Hash Tool**, paste in the path and copy the depot path hash.

#### 4g. Set the length

In node 6, set `sectionDuration` > `stu` to the last line's `startTime` plus its `duration`, plus `200`. The shop opens when that time is up. All times are in thousandths of a second.

For example, V's line lasts `1845` and the vendor's lasts `1748`:

* The vendor's `startTime` is 1845 + 200 = `2045`.
* `stu` is 2045 + 1748 + 200 = `3993`.

<figure><img src="../../.gitbook/assets/native vendors - 09 - line timings.png" alt="Node 6 with its two scnDialogLineEvent entries open, showing startTime and duration"><figcaption><p><em>V's line, a short pause, then the vendor's</em></p></figcaption></figure>

#### 4h. Choose the prompt

The prompt is `screenplayStore` > `options` > 0 > `locstringId` > `ruid`. It is already set to `1865109678755434496`, "What're you selling?". The id of any other spoken line works too, and the game's own lines are already translated.

<details>

<summary>Write your own prompt (optional)</summary>

To write your own words, make up a random 18-digit number. This is your prompt's id. The example uses `440015064513747210`.

1. Set that `ruid` to your id.
2. In `locStore` > `vpEntries`, add an entry. Set `content` to your words, and `variantId` > `ruid` to another made-up number. Note the entry's position in the list, counting from 0. In this scene, the first one you add is `39`.
3.  In `locStore` > `vdEntries`, add an entry with these values:

    | Field                  | Value                                          |
    | ---------------------- | ---------------------------------------------- |
    | `localeId`             | `en_us`                                        |
    | `locstringId` > `ruid` | Your prompt's id                               |
    | `signature` > `val`    | `3`                                            |
    | `variantId` > `ruid`   | The made-up number from your `vpEntries` entry |
    | `vpeIndex`             | The position you noted                         |
4. Make `yourname_fruit_stand\localization\trade_lines.json`, which holds the words. **Set `stringId` to your prompt's id, and both variants to your words.** Putting your id in does not change them:

{% code title="raw\yourname_fruit_stand\localization\trade_lines.json.json" %}
```json
{
  "Header": {
    "WolvenKitVersion": "10.0.0",
    "WKitJsonVersion": "0.0.9",
    "GameVersion": 2500,
    "DataType": "CR2W"
  },
  "Data": {
    "Version": 195,
    "BuildVersion": 0,
    "RootChunk": {
      "$type": "JsonResource",
      "root": {
        "HandleId": "0",
        "Data": {
          "$type": "localizationPersistenceSubtitleEntries",
          "entries": [
            {
              "$type": "localizationPersistenceSubtitleEntry",
              "femaleVariant": "What fruit do you have?",
              "maleVariant": "What fruit do you have?",
              "stringId": "440015064513747210"
            }
          ]
        }
      }
    },
    "EmbeddedFiles": []
  }
}
```
{% endcode %}

5. Make `yourname_fruit_stand\localization\subtitles.json`, which tells the game about that file:

{% code title="raw\yourname_fruit_stand\localization\subtitles.json.json" %}
```json
{
  "Header": {
    "WolvenKitVersion": "10.0.0",
    "WKitJsonVersion": "0.0.9",
    "GameVersion": 2500,
    "DataType": "CR2W"
  },
  "Data": {
    "Version": 195,
    "BuildVersion": 0,
    "RootChunk": {
      "$type": "JsonResource",
      "root": {
        "HandleId": "0",
        "Data": {
          "$type": "localizationPersistenceSubtitleMap",
          "entries": [
            {
              "$type": "localizationPersistenceSubtitleMapEntry",
              "subtitleFile": {
                "DepotPath": {
                  "$type": "ResourcePath",
                  "$storage": "string",
                  "$value": "yourname_fruit_stand\\localization\\trade_lines.json"
                },
                "Flags": "Soft"
              },
              "subtitleGroup": {"$type": "CName", "$storage": "string", "$value": "open_world"}
            }
          ]
        }
      }
    },
    "EmbeddedFiles": []
  }
}
```
{% endcode %}

</details>

#### 4i. Use a different line (optional)

<details>

<summary>Look up any other recorded line</summary>

Any recorded line works, but you have to look up its values. The <a href="https://github.com/spuddeh/cp2077-native-vendor-kit/blob/main/LINES.md" target="_blank">list of 60 lines</a> gives you the scene to open for each one. For others, look through the shops in `base\open_world\vendors`. Use what you find in 4e or 4f, in place of a row from the table. Open the `.scene` the line comes from, then find:

* **Id and animation:** `screenplayStore` > `lines`. Note the line's `itemId` too.
* **Duration:** the `scnDialogLineEvent` in a section node whose `screenplayLineId` is that `itemId`. If it is `0`, the line is never played there, so pick another.
* **Voice tag:** the speaker's `voicetagId` in `actors`. V's lines do not need it.

A vendor's line also needs its mouth file:

1. Get the hash of that scene's path from the Hash Tool.
2. Add `base\localization\en-us.lipmap` to your project, open it, and find the hash in `scenePaths`. Note its position in the list.
3. Go to the same position in `sceneEntries`. Find the voice tag in `actorVoiceTags`, then copy the path at the same position in `animSets`.
4. Delete that lipmap from your project.

{% hint style="warning" %}
**Do not leave the game's lipmap in your project.** It would replace the original for every mod and every scene.
{% endhint %}

</details>

{% hint style="success" %}
**Checkpoint:** `trade.scene` is in `archive\yourname_fruit_stand\quest`, and its graph has four nodes, or three if nobody speaks. If your vendor answers V, `en-us.lipmap` is in `archive\yourname_fruit_stand\localization`.
{% endhint %}
{% endstep %}

{% step %}
### 5. Make the map marker

Make `yourname_fruit_stand\journal\map_pin.journal` from this JSON:

<details>

<summary>map_pin.journal</summary>

{% code title="raw\yourname_fruit_stand\journal\map_pin.journal.json" %}
```json
{
  "Header": {
    "WolvenKitVersion": "10.0.0",
    "WKitJsonVersion": "0.0.9",
    "GameVersion": 2500,
    "DataType": "CR2W"
  },
  "Data": {
    "Version": 195,
    "BuildVersion": 0,
    "RootChunk": {
      "$type": "gameJournalResource",
      "entry": {
        "HandleId": "0",
        "Data": {
          "$type": "gameJournalRootFolderEntry",
          "id": "",
          "entries": [
            {
              "HandleId": "1",
              "Data": {
                "$type": "gameJournalPrimaryFolderEntry",
                "id": "points_of_interest",
                "entries": [
                  {
                    "HandleId": "2",
                    "Data": {
                      "$type": "gameJournalPointOfInterestGroup",
                      "id": "service_points",
                      "entries": [
                        {
                          "HandleId": "3",
                          "Data": {
                            "$type": "gameJournalPointOfInterestMappin",
                            "id": "yourname_fruit_stand",
                            "dynamicEntityRef": {
                              "$type": "gameEntityReference",
                              "names": [{"$type": "CName", "$storage": "string", "$value": "vendor"}],
                              "reference": {
                                "$type": "NodeRef",
                                "$storage": "string",
                                "$value": "$/mod/#yourname_fruit_stand_community"
                              },
                              "type": "EntityRef"
                            },
                            "mappinData": {
                              "$type": "gamemappinsPointOfInterestMappinData",
                              "active": 1,
                              "dynamicMappinDef": {
                                "$type": "TweakDBID",
                                "$storage": "string",
                                "$value": "Mappins.DynamicPointOfInterestMappinDefinition"
                              },
                              "dynamicMappinRadius": 30,
                              "slotName": {"$type": "CName", "$storage": "string", "$value": "UI_Interaction"},
                              "slotOffset": {"$type": "Vector3", "X": 0, "Y": 0, "Z": 0.5},
                              "staticMappinDef": {
                                "$type": "TweakDBID",
                                "$storage": "string",
                                "$value": "Mappins.StaticPointOfInterestMappinDefinition"
                              },
                              "typedVariant": {
                                "HandleId": "4",
                                "Data": {"$type": "gamemappinsCommonVariant", "variant": "ServicePointFoodVariant"}
                              }
                            },
                            "offset": {"$type": "Vector3", "X": 0, "Y": 0, "Z": 2},
                            "staticNodeRef": {"$type": "NodeRef", "$storage": "string", "$value": "$/mod/#yourname_fruit_stand_pin"}
                          }
                        }
                      ]
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    },
    "EmbeddedFiles": []
  }
}
```
{% endcode %}

</details>

Change `variant` to choose the icon:

| Icon          | `variant`                              | Title and description in the game        |
| ------------- | -------------------------------------- | ---------------------------------------- |
| Bar           | `ServicePointBarVariant`               | Title only                               |
| Clothes       | `ServicePointClothesVariant`           | Title only                               |
| Food          | `ServicePointFoodVariant`              | Title only                               |
| Guns          | `ServicePointGunsVariant`              | Title only                               |
| Medicine      | `ServicePointMedsVariant`              | Title only                               |
| Melee weapons | `ServicePointMeleeTrainerVariant`      | Title only                               |
| Junk          | `ServicePointJunkVariant`              | Both                                     |
| Tech          | `ServicePointTechVariant`              | Both                                     |
| Black market  | `Zzz14_ServicePointBlackMarketVariant` | Both                                     |
| Netrunner     | `ServicePointNetTrainerVariant`        | Both                                     |
| Autofixer     | `Zzz01_CarForPurchaseVariant`          | About buying vehicles, so write your own |

The folder names `points_of_interest` and `service_points` must stay as they are. ArchiveXL uses them to add your marker to the game's own list of shops.

<figure><img src="../../.gitbook/assets/native vendors - 10 - map marker.png" alt="The world map with the vendor marker hovered, showing its title and description"><figcaption><p><em>The finished marker</em></p></figcaption></figure>

{% hint style="success" %}
**Checkpoint:** `map_pin.journal` is in `archive\yourname_fruit_stand\journal`.
{% endhint %}
{% endstep %}

{% step %}
### 6. Make the starter

Make `yourname_fruit_stand\quest\vendor.questphase` from this JSON:

<details>

<summary>vendor.questphase</summary>

{% code title="raw\yourname_fruit_stand\quest\vendor.questphase.json" %}
```json
{
  "Header": {
    "WolvenKitVersion": "10.0.0",
    "WKitJsonVersion": "0.0.9",
    "GameVersion": 2500,
    "DataType": "CR2W"
  },
  "Data": {
    "Version": 195,
    "BuildVersion": 0,
    "RootChunk": {
      "$type": "questQuestPhaseResource",
      "graph": {
        "HandleId": "0",
        "Data": {
          "$type": "questGraphDefinition",
          "nodes": [
            {
              "HandleId": "1",
              "Data": {
                "$type": "questInputNodeDefinition",
                "id": 1,
                "socketName": {"$type": "CName", "$storage": "string", "$value": "In1"},
                "sockets": [
                  {
                    "HandleId": "2",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "CutDestination"},
                      "type": "CutDestination"
                    }
                  },
                  {
                    "HandleId": "3",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [
                        {
                          "HandleId": "4",
                          "Data": {
                            "$type": "graphGraphConnectionDefinition",
                            "destination": {
                              "HandleId": "5",
                              "Data": {
                                "$type": "questSocketDefinition",
                                "connections": [{"HandleRefId": "4"}],
                                "name": {"$type": "CName", "$storage": "string", "$value": "start"},
                                "type": "Input"
                              }
                            },
                            "source": {"HandleRefId": "3"}
                          }
                        },
                        {
                          "HandleId": "6",
                          "Data": {
                            "$type": "graphGraphConnectionDefinition",
                            "destination": {
                              "HandleId": "7",
                              "Data": {
                                "$type": "questSocketDefinition",
                                "connections": [{"HandleRefId": "6"}],
                                "name": {"$type": "CName", "$storage": "string", "$value": "Active"},
                                "type": "Input"
                              }
                            },
                            "source": {"HandleRefId": "3"}
                          }
                        }
                      ],
                      "name": {"$type": "CName", "$storage": "string", "$value": "Out"},
                      "type": "Output"
                    }
                  }
                ]
              }
            },
            {
              "HandleId": "8",
              "Data": {
                "$type": "questSceneNodeDefinition",
                "id": 2,
                "interruptionOperations": [
                  {
                    "HandleId": "9",
                    "Data": {"$type": "scnToggleInterruption_InterruptionOperation", "enable": 1}
                  }
                ],
                "sceneFile": {
                  "DepotPath": {
                    "$type": "ResourcePath",
                    "$storage": "string",
                    "$value": "yourname_fruit_stand\\quest\\trade.scene"
                  },
                  "Flags": "Soft"
                },
                "sceneLocation": {
                  "$type": "scnWorldMarker",
                  "nodeRef": {"$type": "NodeRef", "$storage": "string", "$value": "$/mod/#yourname_fruit_stand_spot"},
                  "type": "NodeRef"
                },
                "sockets": [
                  {
                    "HandleId": "10",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "CutDestination"},
                      "type": "CutDestination"
                    }
                  },
                  {"HandleRefId": "5"}
                ]
              }
            },
            {
              "HandleId": "11",
              "Data": {
                "$type": "questJournalNodeDefinition",
                "id": 3,
                "sockets": [
                  {
                    "HandleId": "12",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "CutDestination"},
                      "type": "CutDestination"
                    }
                  },
                  {"HandleRefId": "7"},
                  {
                    "HandleId": "13",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "Failed"},
                      "type": "Input"
                    }
                  },
                  {
                    "HandleId": "14",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "Inactive"},
                      "type": "Input"
                    }
                  },
                  {
                    "HandleId": "15",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "Succeeded"},
                      "type": "Input"
                    }
                  },
                  {
                    "HandleId": "16",
                    "Data": {
                      "$type": "questSocketDefinition",
                      "connections": [],
                      "name": {"$type": "CName", "$storage": "string", "$value": "Out"},
                      "type": "Output"
                    }
                  }
                ],
                "type": {
                  "HandleId": "17",
                  "Data": {
                    "$type": "questJournalEntry_NodeType",
                    "path": {
                      "HandleId": "18",
                      "Data": {
                        "$type": "gameJournalPath",
                        "className": {"$type": "CName", "$storage": "string", "$value": "gameJournalPointOfInterestMappin"},
                        "editorPath": "",
                        "fileEntryIndex": -1,
                        "realPath": "points_of_interest/service_points/yourname_fruit_stand"
                      }
                    },
                    "sendNotification": 0
                  }
                }
              }
            }
          ]
        }
      }
    },
    "EmbeddedFiles": []
  }
}
```
{% endcode %}

</details>

<figure><img src="../../.gitbook/assets/native vendors - 11 - questphase graph.png" alt="The questphase graph: the input node feeding the scene node and the journal node"><figcaption><p><em>One input, two jobs</em></p></figcaption></figure>

It has three nodes. The first runs when a save loads. It starts the second, which plays your scene, and the third, which turns the marker on.

These values must match the other parts:

| Field                       | Must match                              |
| --------------------------- | --------------------------------------- |
| `sceneFile`                 | The path of your scene                  |
| `sceneLocation` > `nodeRef` | The spot from step 3                    |
| The socket named `start`    | The scene's entry point name            |
| `realPath`                  | The ids in the journal, joined with `/` |

`sendNotification` stays at `0`. Its default is `1`, which is meant for announcing new journal entries.

**For a vendor with no marker,** open the finished file's graph and delete the journal node. Then skip steps 5 and 7, and leave out the marker group in step 3.

{% hint style="success" %}
**Checkpoint:** `vendor.questphase` is in `archive\yourname_fruit_stand\quest`, next to `trade.scene`.
{% endhint %}
{% endstep %}

{% step %}
### 7. Use your own words on the marker (optional)

The map takes a shop's title and description from its icon, so your own words need a small script. Skip this part to keep the game's words.

In **resources**, make `r6\scripts\yourname_fruit_stand\yourname_fruit_stand.reds`:

{% code title="resources\r6\scripts\yourname_fruit_stand\yourname_fruit_stand.reds" %}
```swift
module yourname_fruit_stand

// The map's tooltip takes its words from the icon. This replaces them for this vendor's marker only.
@wrapMethod(WorldMapTooltipController)
public func SetData(const data: script_ref<WorldMapTooltipData>, menu: ref<WorldMapMenuGameController>) -> Void {
  wrappedMethod(data, menu);
  let entry: wref<JournalEntry> = Deref(data).journalEntry;
  if !IsDefined(entry) || NotEquals(entry.GetId(), "yourname_fruit_stand") {
    return;
  }
  inkTextRef.SetText(this.m_titleText, GetLocalizedTextByKey(n"yourname-fruit-stand-marker-title"));
  inkTextRef.SetText(this.m_descText, GetLocalizedTextByKey(n"yourname-fruit-stand-marker-description"));
  inkWidgetRef.SetVisible(this.m_descText, true);
  inkWidgetRef.SetVisible(this.m_lineBreak, true);
}
```
{% endcode %}

* The `module` name must be unique to your mod.
* The id in `NotEquals` is the marker's id from step 5.
* The two `n"..."` names are the marker keys from step 2.

{% hint style="success" %}
**Checkpoint:** `yourname_fruit_stand.reds` is in `resources\r6\scripts\yourname_fruit_stand`.
{% endhint %}
{% endstep %}

{% step %}
### 8. Register everything

World Builder's import made `yourname_fruit_stand.xl`, which loads the sectors. The rest goes in a second one.

{% hint style="warning" %}
**Do not add these lines to the `.xl` that World Builder generates.** That file is rewritten every time you import, so your changes would disappear.
{% endhint %}

In **resources**, make `archive\pc\mod\yourname_fruit_stand_vendor.xl`:

{% code title="resources\archive\pc\mod\yourname_fruit_stand_vendor.xl" %}
```yaml
quest:
  phases:
    - path: yourname_fruit_stand\quest\vendor.questphase
      parent: cyberpunk2077.quest

localization:
  onscreens:
    en-us: yourname_fruit_stand\localization\en-us.json
  subtitles:
    en-us: yourname_fruit_stand\localization\subtitles.json
  lipmaps:
    en-us: yourname_fruit_stand\localization\en-us.lipmap

journal:
  - yourname_fruit_stand\journal\map_pin.journal
```
{% endcode %}

Remove the lines for anything you did not make: `subtitles` without your own prompt, `lipmaps` without a vendor line, `journal` without a marker.

{% hint style="success" %}
**Checkpoint:** your project has two `.xl` files: `yourname_fruit_stand.xl` and `yourname_fruit_stand_vendor.xl`.
{% endhint %}
{% endstep %}

{% step %}
### 9. Test it

Install the mod again, the same way as in step 3a. Then start the game and load a save.

Check these in order:

1. The marker is on the map, with the right icon and words.
2. The vendor is standing at their spot, in the right clothes.
3. The prompt shows when V walks up.
4. V speaks, the vendor answers, and the shop opens.
5. The stock and money are right. Buy something and sell something.
6. Close the shop. The prompt comes back.

<figure><img src="../../.gitbook/assets/native vendors - 12 - finished vendor.png" alt="The vendor at their counter with the trade prompt showing"><figcaption><p><em>The finished vendor</em></p></figcaption></figure>
{% endstep %}
{% endstepper %}

### Common mistakes

| What you see                        | Where to look                                                                                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nothing at all                      | Check the ArchiveXL and TweakXL logs for errors. Check that both `.xl` files were installed.                                                                   |
| A marker but no vendor              | Step 3: the community's appearance list is empty, or the entry's character record does not match the `.yaml`.                                                  |
| A vendor but no prompt              | Step 4c: one of the three community names is wrong. Step 6: the `start` socket does not match the scene's entry point.                                         |
| A vendor but no marker              | Step 3: the marker's group is not `AlwaysLoaded`, or its Node Ref does not match `staticNodeRef`.                                                              |
| The shop opens empty                | Step 1: `vendorType` is missing.                                                                                                                               |
| The game crashes when V speaks      | Step 4: the lipsync sets, performer list or voice tags were removed.                                                                                           |
| The vendor talks with a still mouth | Step 4: the lipmap's hashes or voice tag are wrong. It also happens when the game's voices are not in English.                                                 |
| The vendor stands in an odd pose    | Step 3: the workspot does not fit the body. Swap `generic__` and `big__`.                                                                                      |
| Stock changes do not show           | The stock is stored in the save. Load a save from before V met the vendor, or stay away for longer than the restock time. Opening the shop restarts the clock. |

### Notes and limits

**The game hides some items on purpose.** If one item never shows, check this list first:

| Item                                               | Hidden when                              |
| -------------------------------------------------- | ---------------------------------------- |
| Health items and grenades                          | V already has the same or better quality |
| Iconic weapons                                     | V owns it, including in the stash        |
| Quickhacks                                         | V already has it                         |
| Crafting specs                                     | V already knows it                       |
| Crafting parts, and anything tagged `HideAtVendor` | Always                                   |
| Cyberware                                          | Always, except at a ripperdoc            |

**A `Gunsmith` adds items of its own.** At each restock, the game adds weapons that match V's best combat skill. Use another `vendorType` to stop it.

**The marker uses the game's own shop icons.** A custom icon picture is not covered.
