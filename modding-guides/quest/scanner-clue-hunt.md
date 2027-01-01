---
description: V scans clues around a place, and the objective counts them as [1/3].
icon: box-magnifying-glass
---

# Scanner clue hunt

## Summary

This guide builds a small investigation for your quest. V turns on the scanner, finds three clues and scans each one.

It covers:

* Making a base game clue your own
* Writing the title and text the scanner shows
* Telling your quest that a clue was scanned
* Counting the clues on the objective, then closing it

Applies to game versions 2.31, 2.5 and 2.51.

### Wait, this is not what I want!

* For a text V picks up and reads, check out [Creating custom shards](/broken/pages/71e5c01cce3abd5862f38004cc8e0cd742545d70)
* To change what the scanner says about an NPC, check out [Changing NPCs](/broken/pages/ad3d65bef1c93b29e045e6728c8bc2369841edbf)

## Requirements

### Tools

* [WolvenKit](https://github.com/WolvenKit/WolvenKit)
* [World Builder](/broken/pages/5bc2f166e01181b7145615ca1c3432b3acf8c607), to place the clues
* [ArchiveXL](/broken/pages/474be09356641e30bd4dd4a74fc65b9d7e7fe594) and [TweakXL](/broken/pages/044789e122bf7db6bd6980a9e4fb00d2dacf8216)

### Knowledge

* You need a quest that already starts and shows an objective, with its own `.journal` and quest phase. This guide adds the clues to it.
* You need to have a basic understanding of:
  * [Quest and Scene Node Definitions](/broken/pages/7ab14011720106ca9b083661a04c0ca49bccf99b)
  * [Quest facts](/broken/pages/40f7e9458153f9fed7d8d6dcedba7b7a67898ead)
  * [Node Refs](/broken/pages/d60486949a30a688f9132920ba8f84f47e46b7aa)
  * [Translation files](/broken/pages/e908f9b6bf77b82ddfb441b8de9ba27387b6c1fa), where your texts go

{% hint style="warning" %}
The path `mod\mymod\…` and every name with `mymod` in this guide are _examples_. Use your own.
{% endhint %}

## How the pieces fit

Each clue uses the same name in several files. Here's the first one, a blood stain:

| Piece                | Name in this guide          | Where it goes                     |
| -------------------- | --------------------------- | --------------------------------- |
| The object           | `mymod_clue_blood.ent`      | your WolvenKit project            |
| The scanner text     | `scanning.mymod_clue_blood` | a `.yaml` file                    |
| The fact a scan sets | `mymod_clue_blood`          | the `.ent`, then your quest phase |

Build the first clue and test it on its own. The other two are copies of it.

## 1. Copy a clue from the game

One activity in the Badlands has a clue of each kind:

| Clue                  | File                          |
| --------------------- | ----------------------------- |
| A stain on the ground | `ma_bls_ina_se1_07_trail.ent` |
| An object             | `ma_bls_ina_07_case.ent`      |

Both are in this folder:

```
base\open_world\minor_activities\badlands\inland_avenue_se1\ma_bls_ina_07\entities
```

1. Search for the file name in the **Asset Browser**.
2. Right click it and pick **Add selected items to project**.
3. In the **Project Explorer**, right click the file and pick **Rename**. The window shows its full path.
4. Replace the path with `mod\mymod\entity\mymod_clue_blood.ent`. This moves and renames the file.

### Change how it looks

Open your `.ent`. Click **Editor Mode** and pick **Default**, because **Easy** hides a field you need later. Then expand `components`.

* **For a stain:** select the `entDecalComponent`. Set `material` to the decal you want.
* **For an object:** select the `entMeshComponent`. Set `mesh` to the model you want. Click the refresh button next to `meshAppearance`, then pick an appearance from its list.

You can keep the blood stain as it is for this guide.

## 2. Set what the scan does

Stay in `components` and expand `gameScanningComponent`. Open `clues`, then entry `0`. Set these fields:

| Field         | Value                                                   |
| ------------- | ------------------------------------------------------- |
| `clueGroupID` | `mymod_clue_blood`. Give each clue its own              |
| `clueRecord`  | `scanning.mymod_clue_blood`. You'll create it at step 3 |

WolvenKit turns the name of your own record into a number and leaves the name empty.

<figure><img src="../../.gitbook/assets/clue-scanning-component.png" alt=""><figcaption><p>Step 2 in WolvenKit 10.0.0-beta.1: the clue inside the scanning component</p></figcaption></figure>

### Add the fact

The fact tells your quest that V scanned this clue.

1. Select `facts`. The blood stain already has one entry. The case has none, so click the yellow plus.
2. Keep one entry and set its three fields:

| Field           | Value              |
| --------------- | ------------------ |
| `factName`      | `mymod_clue_blood` |
| `factValue`     | 1                  |
| `operationType` | `Set`              |

### Give the object a scan time

The scan time is `timeNeeded`, the last field of the `gameScanningComponent`. The blood stain already has 1 second.

The case has 0. Set it to 1. Otherwise the clue counts as soon as V raises the scanner, before the player looks at it.

### Leave one empty scan step

`extendedClueRecords` is the list of steps a scan goes through. Keep exactly one entry. The case has two, so delete one with its bin icon. Click the icon again to confirm.

Set the entry you kept like this:

| Field        | Value                                 |
| ------------ | ------------------------------------- |
| `clueRecord` | delete the text. Its number becomes 0 |
| `percentage` | 0                                     |
| `facts`      | an empty list                         |

{% hint style="warning" %}
Don't delete this entry. With an empty list, V can still scan the clue, but the game never sets your fact. Your counter then stays at \[0/3].
{% endhint %}

<details>

<summary>Show the JSON</summary>

**FocusClueDefinition, entry 0 of `clues`**

```json
{
  "$type": "FocusClueDefinition",
  "clueGroupID": { "$type": "CName", "$storage": "string", "$value": "mymod_clue_blood" },
  "clueRecord": { "$type": "TweakDBID", "$storage": "string", "$value": "scanning.mymod_clue_blood" },
  "conclusionQuestState": "Undefined",
  "extendedClueRecords": [
    {
      "$type": "ClueRecordData",
      "clueRecord": { "$type": "TweakDBID", "$storage": "uint64", "$value": "0" },
      "facts": [],
      "percentage": 0,
      "wasInspected": 0
    }
  ],
  "facts": [
    {
      "$type": "SFactOperationData",
      "factName": { "$type": "CName", "$storage": "string", "$value": "mymod_clue_blood" },
      "factValue": 1,
      "operationType": "Set"
    }
  ],
  "factToActivate": { "$type": "CName", "$storage": "string", "$value": "None" },
  "isEnabled": 1,
  "isProgressing": 1,
  "qDbCallbackID": 0,
  "useAutoInspect": 0,
  "wasInspected": 0
}
```

</details>

<br>

## 3. Write the scanner text

A clue shows a title and a text. Both come from your translation file.

### Add the texts

Open the translation file with your on-screen texts. Add two entries:

| `secondaryKey`          | `femaleVariant`                                   |
| ----------------------- | ------------------------------------------------- |
| `mymod-clue-blood-name` | Blood stain                                       |
| `mymod-clue-blood-desc` | Still wet. Somebody was dragged towards the gate. |

If you don't have this file yet, the [shard guide](/broken/pages/71e5c01cce3abd5862f38004cc8e0cd742545d70) creates one step by step.

### Create the record

1. Click **New File**, then pick **TweakDB** and **TweakXL file**.
2. Name it `mymod_clues.yaml`. WolvenKit puts it in `resources\r6\tweaks\` and opens it in your text editor.
3. Replace its content with this and save it:

```yaml
scanning.mymod_clue_blood:
  $base: scanning.ma_bls_ina_07_blood_trail_conclusion
  localizedName: mymod-clue-blood-name
  localizedDescription: mymod-clue-blood-desc
```

`$base` copies a record from the game. You can look at it in WolvenKit's **Tweak Browser**.

### Set the name on top of the scanner

The name at the top of the scanner comes from the `.ent`. It needs your key as a number:

1. Open `Tools > Hash Tool`.
2. Paste `mymod-clue-blood-name` into the **Text** field.
3. Copy the number next to **CName (FNV1A64)**. Take the left one, without letters.
4. Go back to your `.ent`. Select `entity` and find `displayName`. If `entity` isn't there, set **Editor Mode** to **Default**.
5. Set its **Value** to `LocKey#` followed by the number. Here it's `LocKey#6077854010143259972`.

{% hint style="info" %}
If you type the key itself here, V sees `MYMOD-CLUE-BLOOD-NAME` on the scanner.
{% endhint %}

## 4. Place the clue

1. Install your mod so the game can load your `.ent`.
2. In World Builder, open the **Spawned** tab. Type `mymod_clues` as the group name and click **Add group**.
3. Open the **Spawn New** tab. Pick your group as the **Target group**.
4. Set **Object type** to **Entity** and **variant** to **Template**.
5. Paste `mod\mymod\entity\mymod_clue_blood.ent` into the search field. World Builder finds no match and asks if you want it anyway. Click **Spawn**.
6. Go back to the **Spawned** tab and move the clue where V should find it.
7. Expand **World Node** and set **Node Ref** to `$/mod/#mymod_clue_blood`.
8. Click the save icon on the row of your group.
9. In the **Projects** tab, expand your group and click **Add to Export**.
10. In the **Export** tab, click **Full export**.
11. Quit the game. In WolvenKit, pick `File > Import > Import object spawner .json` and open the exported file.
12. Install your mod again and start the game.

The [export guide](/broken/pages/ebd203cc9fa1861b0d456ee08b1c225ec955414b) explains the export options.

Some models have their centre in the middle, so they sink into the ground. If that happens, move the clue up until it rests on the floor.

{% hint style="success" %}
**Checkpoint:** make a save, then turn on the scanner. The clue glows, and scanning it shows your title and text.

Load that save for your next tests. Once you've scanned the clue, its fact stays set.
{% endhint %}

### Make the other clues

This guide calls them `mymod_clue_cuffs` and `mymod_clue_bag`. For the case, start from the object at step 1.

For another object, copy your finished `.ent`. Right click it in the **Project Explorer** and pick **Copy**, then **Paste** on the folder. Rename the copy and change its model.

Each clue needs its own:

* `.ent` file
* `clueGroupID`, `clueRecord` and `factName`
* two texts and one record in the `.yaml`
* `displayName` number
* Node Ref

## 5. Turn on the counter

Open your `.journal` and find your objective, a `gameJournalQuestObjective`. Set `counter` to the number of clues, here 3.

The game now writes \[0/3] after the objective's text.

## 6. Count the clues in your quest phase

Open your quest phase in the **Quest Phase Editor** tab. Right click an empty spot to add a node. Type its name to find it. The arrow next to a name opens a list of templates.

You already have a Journal node that opens the objective. Everything below starts from its `Out`.

**Add these two nodes for each clue:**

1. **PauseCondition**, with the **Fact Comparison** template. Set `factName` to `mymod_clue_blood`. The template already compares it to 1.
2. **Journal**, with the **Objective Counter** template. In its `path`, copy `className`, `fileEntryIndex` and `realPath` from the Journal node that opens the objective. `realPath` has two lines. Type in the lower one, because the upper one is only a filter.

**Give the counter its `Increment` input.** The template doesn't have it, and nothing counts without it:

1. Select the counter node and expand `sockets`.
2. Select the entry called `Active` and change its `name` to `Increment`.
3. Save the file, close it and open it again. The node now shows `Increment`.

**Connect them:**

1. Drag a link from the `Out` of the Journal node that opens the objective to the PauseCondition's `In`.
2. Drag a link from the PauseCondition's `Out` to the counter's `Increment`.

With three clues you have three pairs. Select a finished node and press Ctrl+D to copy it, then change the fact. All three pairs start from the same `Out`.

<figure><img src="../../.gitbook/assets/clue-phase-graph.png" alt=""><figcaption><p>Steps 6 and 7 in WolvenKit 10.0.0-beta.1: one pair of nodes per clue, and the branch that closes the objective</p></figcaption></figure>

If V scans a clue before the objective opens, it still counts. The counter goes up as soon as the objective appears.

<details>

<summary>Show the JSON</summary>

**questJournalNodeDefinition, the counter**

```json
{
  "$type": "questJournalNodeDefinition",
  "type": {
    "$type": "questJournalQuestObjectiveCounter_NodeType",
    "path": {
      "$type": "gameJournalPath",
      "className": { "$type": "CName", "$storage": "string", "$value": "gameJournalQuestObjective" },
      "editorPath": "",
      "fileEntryIndex": 1,
      "realPath": "quests/minor_quest/mymod_quest/mymod_phase/mymod_find_clues"
    }
  }
}
```

</details>

<br>

## 7. Close the objective

Add these three nodes:

1. A **PauseCondition** with **No Template**, which waits for all the clues.
   * Select `condition`, click the yellow plus and create a `questLogicalCondition`. Its `operation` is already `AND`.
   * Select `conditions` and add a `questFactsDBCondition`.
   * Set its `type` to a `questVarComparison_ConditionType`, with `mymod_clue_blood` as the `factName`.
   * Right click the finished condition and pick **Duplicate in Array/Buffer** for each other clue. Change the `factName` of each copy.
2. A **PauseCondition** with the **Realtime Delay** template, set to 1 second. V gets to see \[3/3] before the objective closes.
3. A **Journal** node with the **Quest Entry** template. Give it the same `path` as the counter.

{% hint style="warning" %}
Don't use the **Journal Entry** template here. It takes the objective off the screen, but the journal doesn't mark it as completed.
{% endhint %}

**Connect them:**

1. Drag a link from the `Out` that opens the objective to the first node's `In`.
2. Link the first node's `Out` to the delay's `In`.
3. Link the delay's `Out` to the `Succeeded` input of the Journal node.
4. Carry on with your quest from that Journal node's `Out`.

<details>

<summary>Show the JSON</summary>

**questPauseConditionNodeDefinition, waiting for all three clues**

```json
{
  "$type": "questPauseConditionNodeDefinition",
  "condition": {
    "$type": "questLogicalCondition",
    "conditions": [
      {
        "$type": "questFactsDBCondition",
        "type": {
          "$type": "questVarComparison_ConditionType",
          "comparisonType": "Greater",
          "factName": "mymod_clue_blood",
          "value": 0
        }
      },
      {
        "$type": "questFactsDBCondition",
        "type": {
          "$type": "questVarComparison_ConditionType",
          "comparisonType": "Greater",
          "factName": "mymod_clue_cuffs",
          "value": 0
        }
      },
      {
        "$type": "questFactsDBCondition",
        "type": {
          "$type": "questVarComparison_ConditionType",
          "comparisonType": "Greater",
          "factName": "mymod_clue_bag",
          "value": 0
        }
      }
    ],
    "operation": "AND"
  }
}
```

</details>

<br>

{% hint style="success" %}
**Checkpoint:** each scan adds one to the counter. After the last one, the objective closes and your quest moves on.
{% endhint %}

### Let V skip the hunt

V may find what the clues lead to without scanning them all. Your quest would then wait for the missing clues.

If V can do that in your quest, set a fact when it happens. Then use two logical conditions, one inside the other:

* The outer one has `operation` set to `OR`.
* Its first condition is the `AND` you built above.
* Its second condition checks your new fact.

## Troubleshooting

| Symptom                                                    | Cause                                                                                                                                                           |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| You scan the clue and the counter stays at \[0/3]          | The counter node has no `Increment` input (step 6), `extendedClueRecords` is empty (step 2), or the fact has a different name in the `.ent` and the quest phase |
| The clue is listed twice on the scanner                    | The entry in `extendedClueRecords` has a record. Set it to 0                                                                                                    |
| The scanner shows a key in capitals                        | `displayName` has the key. It needs `LocKey#` and the number (step 3)                                                                                           |
| The title or the text is missing                           | The keys in the `.yaml` and in the translation file are different                                                                                               |
| The clue isn't in the world                                | You didn't import the export into WolvenKit, the path to your `.ent` is wrong, or the clue has no Node Ref (step 4)                                             |
| A clue counts before V looks at it                         | `timeNeeded` is 0 (step 2)                                                                                                                                      |
| The objective goes away but isn't completed in the journal | The last Journal node isn't a **Quest Entry** (step 7)                                                                                                          |
| No \[0/3] after the objective                              | `counter` is 0 in the journal (step 5)                                                                                                                          |

## See it in the game's files

* `base\quest\minor_quests\mq008\phases\mq008_02_shooting_contest.questphase` counts points on an objective with the same node.
* `ma_bls_ina_se1_07_phase.questphase` (search for it in the **Asset Browser**) waits for the fact of the blood trail you copied at step 1.
