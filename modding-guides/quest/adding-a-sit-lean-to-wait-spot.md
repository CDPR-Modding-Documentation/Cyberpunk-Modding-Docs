---
description: V leans on a railing or sits down, the screen fades, and it's hours later.
icon: stopwatch
---

# Adding a sit/lean to wait spot

## Summary

This guide adds a waiting spot to your quest. V walks up to a railing and picks "Lean and wait". The screen goes dark and the clock moves to the evening. When the picture comes back, V is standing next to the railing.

It covers:

* Placing the spot and its prompt
* Putting V into the pose
* Getting V up again with the gun working as before
* Moving the clock while the screen is dark
* Carrying on when the player waits in some other way

The example is a railing. For a chair, use the chair values in each step.

Applies to game versions 2.5 and 2.51.

### Wait, this is not what I want!

* For a seat V can use at any time, outside of a quest, check out the [Native Interactions Framework](/broken/pages/f562f2dc32494a20cd4c6a0ccaf492ebeb40da84)
* For an NPC who sits or leans, check out [Placing AISpot nodes](/broken/pages/b6d1b4c2ad3c3dde55ac8853c2ac79a93da665e6)

## Requirements

### Tools

* [WolvenKit](https://github.com/WolvenKit/WolvenKit)
* [World Builder](/broken/pages/c3d75dd50566793afc58ebc21bf44fbce820564e), to place the spot

### Knowledge

* You need a quest phase that already runs, and a scene file you can add to it. Check out [Creating custom scenes](/broken/pages/52301e326d321f676fe83e52bfc24eaa59a7f808).
* You need to have a basic understanding of:
  * [Quest facts](/broken/pages/4584f3728fb35597208e848aff5bcafe41c5ce45)
  * [Node Refs](/broken/pages/5c619a57deef3b99619290294bcee1dd7bdfd4a0)
  * [Scene sockets](/broken/pages/46b608b98650c83c4e089a2ddfdb37c0816ef538)

{% hint style="warning" %}
The path `mod\mymod\…` and every name with `mymod` in this guide are _examples_. Use your own.
{% endhint %}

## How the pieces fit

The scene shows the prompt and moves V. The quest phase fades the screen and changes the clock. They talk through three facts:

| Fact                 | Who sets it     | Meaning                           |
| -------------------- | --------------- | --------------------------------- |
| `mymod_wait_taken`   | the scene       | V picked the prompt               |
| `mymod_wait_release` | the quest phase | the clock has moved, V can get up |
| `mymod_wait_done`    | the quest phase | the screen is back                |

Open your scene in the **Scene Editor** tab, and your quest phase in the **Quest Phase Editor** tab. Both have the graph on the right and the properties of the selected node on the left.

* **To add a node**, right click an empty spot in the graph and type its name. The arrow next to a name opens a list of templates.
* **To fill an empty field**, select it and click the yellow plus. Pick the type in the window that opens.
* **If a text field is too narrow to type in**, drag the edge of the panel to make it wider.

{% hint style="info" %}
Keep only one of the two files open while you edit. The panel can stay on a node from the other file.
{% endhint %}

The JSON blocks are there as a reference. Don't copy `id` fields, WolvenKit assigns them.

## 1. Place the spot

You need three things in the world: a marker for the prompt, a spot for the pose and an area around them.

**Add the marker:**

1. In World Builder, spawn a **Meta > Static Marker** where V will stand to see the prompt.
2. Open **World Node** and set its **Node Ref** to `$/mod/#mymod_wait_prompt`.

**Add the spot:**

1. Pick **AI > AI Spot** in World Builder's spawn list. The list shows `.workspot` files.
2. Search for a file from the table below and spawn it at the railing. A body shows you the pose.
3. Set its **Node Ref** to `$/mod/#mymod_wait_pose`.
4. Leave **Is Infinite** ticked.
5. Leave its markings empty, so no NPC takes it.

| Pose                 | File                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------- |
| Leaning on a railing | `base\workspots\common\rail\player__stand_rail_lean_front__stand_around__01.workspot` |
| Sitting on a chair   | `base\workspots\player\chair\player__sit_chair__sit_around__01.workspot`              |

Search for `player__` with the file type `.workspot` in the **Asset Browser** to see the others. Pick one that starts with `player__`. The rest are made for NPCs.

**Line them up:**

* The spot's arrow is the way V faces. Point it at the railing, or away from the back of the chair.
* For a railing, keep the spot about 0.2 m away from it. V's feet go there.
* Keep the marker within 1.5 m of the spot, and turn it the same way.

**Add the area:** the scene starts when V walks into it.

1. Make a new group. Click the plus on its row, so new objects go into it.
2. Spawn four **Area > Outline Marker**. They all appear at the same point.
3. Move them about 15 m from the spot, one on each side. Go around the spot in order.
4. Move them 1 m below the ground and set their **Height** to 6. V has to be inside the box, feet included.
5. Spawn an **Area > Trigger Area** outside that group. Pick the group in its **Outline Path**.
6. Set **Trigger Type** to **Quest Notifier**. Leave **Trigger Channels** as it is.
7. Set its **Node Ref** to `$/mod/#mymod_wait_area`.

[Setting area outlines](/broken/pages/87cb9ce0d3c3396e12f4f7805a4eaf05af5ab7a4) shows outlines in more detail.

**Export them:**

1. Save your group, then find it in the **Projects** tab and click **Add to Export**.
2. In the **Export** tab, type a **Project Name** and set the **Sector Category** to **AlwaysLoaded**.
3. Click **Full export**.
4. In WolvenKit, pick **File > Import > Import object spawner .json** and choose the file.

The [export guide](/broken/pages/b4842cb4fe73abebdbd9c69240708d965808c58f) has every step.

## 2. Show the prompt

The scene has only V in it.

<figure><img src="../../.gitbook/assets/wait-scene-graph.png" alt=""><figcaption><p>The finished scene in WolvenKit 10.0.0-beta.1: prompt, pose, wait, then getting up</p></figcaption></figure>

1. Open your scene in the **Scene Editor** tab. In **Actors & Props**, check that V is in `playerActors`.
2. In the **Dialogue** tab, click **+ Add Option**. Type a **LocString ID** from the table below.
3. Tick **Create embedded text?** and write the same words in **Embedded Text**. Click **Finish**.
4. Add a **Choice** node after the Start node. It already has one entry in `options`. Set its `screenplayOptionId` to your prompt.
5. Set the fields in the second table. `shapeParams` is empty, so click its yellow plus first.

| Prompt        | LocString ID          |
| ------------- | --------------------- |
| Lean and wait | `2054869672252227584` |
| Sit and wait  | `2104079250819997700` |

These two are the game's own prompts, so they're already translated.

{% hint style="warning" %}
The game never shows the embedded text. It's only a name for WolvenKit's lists. With no ID, the prompt has a title and a key but no words.
{% endhint %}

For words of your own, you need two more files. Check out "Write your own prompt" in [Custom Vendors (No Framework)](/broken/pages/bc1207c189e0087036bd3c1c0eb9475c709d6f9b).

The fields to set:

| Field                               | Value                                    |
| ----------------------------------- | ---------------------------------------- |
| `mode`                              | `attachToWorld`                          |
| `atwParams.visualizerStyle`         | `onScreen`, the default                  |
| `displayNameOverride`               | a short title, like `Railing` or `Chair` |
| `shapeParams.preset`                | `small`                                  |
| `shapeParams.customActivationRange` | 2.5                                      |
| `shapeParams.customIndicationRange` | 2.5                                      |
| `shapeParams.activationYawLimit`    | 360                                      |

The prompt shows up where the scene is. You'll put the scene on your marker at step 5, so leave `atwParams.entityPosition` at 0, 0, 0.

{% hint style="warning" %}
Set `mode` first. With the default, `attachToScreen`, the prompt follows V everywhere in the city.
{% endhint %}

### Hide the prompt in combat

Open the first entry of the node's `options`:

1. Set `questCondition` to a `questCharacterCondition`.
2. Set its `type` to a `questCharacterCombat_ConditionType`.
3. Tick `isPlayer` and `inverted`.

To show the game's small clock icon, add an item to the entry's `iconTagIds` and type `ChoiceCaptionParts.WaitIcon`.

### Keep V's eyes up

The prompt is on the ground, so V looks at the floor while choosing. Fix it with `lookAtParams`:

1. Set it to a `scnChoiceNodeNsAdaptiveLookAtParams`.
2. Set `auxiliaryRelativePoint` to X 0, Y 5, Z 1.6.

V now looks straight ahead while choosing. The leaning pose itself looks down over the railing.

The base game `base\quest\side_quests\sq024\scenes\sq024_05_big_race.scene` has a prompt like this one if you want to take a look.

<details>

<summary>Show the JSON</summary>

**scnChoiceNode, the fields to change**

```json
{
  "$type": "scnChoiceNode",
  "atwParams": {
    "$type": "scnChoiceNodeNsAttachToWorldParams",
    "customEntityRadius": 0,
    "entityOrientation": { "$type": "Quaternion", "i": 0, "j": 0, "k": 0, "r": 1 },
    "entityPosition": { "$type": "Vector3", "X": 0, "Y": 0, "Z": 0 },
    "visualizerStyle": "onScreen"
  },
  "displayNameOverride": "Railing",
  "lookAtParams": {
    "$type": "scnChoiceNodeNsAdaptiveLookAtParams",
    "auxiliaryRelativePoint": { "$type": "Vector3", "X": 0, "Y": 5, "Z": 1.6 },
    "blendLimit": 0.3,
    "distantSlotName": "Chest",
    "nearbySlotName": "Head",
    "referencePointFullEffectAngle": 0,
    "referencePointFullEffectDistance": 5,
    "referencePointNoEffectAngle": 63,
    "referencePointNoEffectDistance": 0,
    "referencePoints": []
  },
  "mode": "attachToWorld",
  "options": [
    {
      "$type": "scnChoiceNodeOption",
      "iconTagIds": [ "ChoiceCaptionParts.WaitIcon" ],
      "questCondition": {
        "$type": "questCharacterCondition",
        "type": {
          "$type": "questCharacterCombat_ConditionType",
          "inverted": 1,
          "isPlayer": 1
        }
      },
      "type": { "$type": "gameinteractionsChoiceTypeWrapper", "properties": 1 }
    }
  ],
  "shapeParams": {
    "$type": "scnInteractionShapeParams",
    "activationBaseLength": 1,
    "activationHeight": 3,
    "activationYawLimit": 360,
    "customActivationRange": 2.5,
    "customIndicationRange": 2.5,
    "preset": "small"
  }
}
```

</details>

<br>

## 3. Put V in the pose

1. Add a **FactsDBManager** node with the **Set Fact (Exact)** template. Set `mymod_wait_taken` to 1. Link the Choice node's option to its `In`.
2. Add a **Section** node after it. Set its `sectionDuration` to 2000.
3. Add a `scneventsSocket` event to its `events`, at time 0. In its `osockStamp`, set `name` to 2 and `ordinal` to 0.
4. Right click the section node and pick **Add Event Socket**. It now has an `Event0` output.
5. Add a **UseWorkspot** node. Drag a link from `Event0` to its `In`.
6. Set the fields below.

| Field                                                                                                        | Value                    |
| ------------------------------------------------------------------------------------------------------------ | ------------------------ |
| `entityReference.reference`                                                                                  | `#player`                |
| `paramsV1.function`                                                                                          | `UseWorkspot`            |
| `paramsV1.workspotNode`                                                                                      | `$/mod/#mymod_wait_pose` |
| `paramsV1.isPlayer`                                                                                          | ticked                   |
| `paramsV1.entryId`                                                                                           | 2                        |
| `teleport`, `instant`, `enableIdleMode`, `isWorkspotInfinite`, `changeWorkspot`, `jumpToEntry` in `paramsV1` | all ticked               |

Then add a **PauseCondition** node with the **Fact Comparison** template. Set it to `mymod_wait_release`, `Greater` and 0. Link the section's `OnEnd` to it.

{% hint style="warning" %}
Make sure the fact comes before the pose. If the quest phase doesn't know yet, step 6 can switch the scene off while V is on the railing.
{% endhint %}

## 4. Get V up

{% hint style="warning" %}
Don't end the pose with a UseWorkspot node alone. V's gun then stays lowered, and it's still lowered after saving and loading.
{% endhint %}

The base game plays a short animation that also gives V full control back. You can copy it from one of its scenes.

### Copy the events

| Pose    | Scene to copy from                                                 | Section length |
| ------- | ------------------------------------------------------------------ | -------------- |
| Railing | `base\quest\main_quests\part1\q110\scenes\q110_01_sermon.scene`    | 3800 ms        |
| Chair   | `base\quest\minor_quests\mq019\scenes\mq019_01_notell_motel.scene` | 2867 ms        |

1. Search for the scene in the **Asset Browser**. If it's listed more than once, take the last one. **File Information** shows the path of the one you click.
2. Right click it and pick **Open without adding to project**.
3. Find the section with the search field at the top right of the scene. Use the text for your pose:
   * Railing: `stand_rail_lean0__2h_on_rail__01__to__stand`
   * Chair: `sit_chair_lean180__2h_on_lap__01__to__stand`
4. In **Node Properties**, click `events` to select it. Right click it and pick **Copy Array Contents**.
5. In your own scene, add a **Section** node after the PauseCondition.
6. Click its `events`, right click and pick **Paste Selection into Array/Buffer**.
7. Type the length from the table in the section's `sectionDuration`.

### Keep seven of them

Delete every event that isn't in this list. Click `events`, then the bin next to an event, then the second bin.

Both scenes have two `scneventsSocket` events at the end. Keep one of them.

| Event                                      | Railing starts at | Chair starts at |
| ------------------------------------------ | ----------------- | --------------- |
| `scnPlaySkAnimEvent`                       | 0                 | 0               |
| `scnIKEvent` with `chainName` `ikLeftArm`  | 0                 | 0               |
| `scnIKEvent` with `chainName` `ikRightArm` | 0                 | 0               |
| `scnGameplayTransitionEvent`               | 3299              | 2366            |
| `scneventsSetAnimFeatureEvent`             | 3799              | 2866            |
| `scnUnmountEvent`                          | 3799              | 2866            |
| `scneventsSocket`                          | 3799              | 2866            |

<figure><img src="../../.gitbook/assets/wait-get-up-timeline.png" alt=""><figcaption><p>The section that gets V up. The socket at the end starts the next node. WolvenKit 10.0.0-beta.1</p></figcaption></figure>

### Point them at your V

The events still point at V's number in the other scene. Each of these fields has a list of the actors in your scene. Pick V:

| Event                                                                 | Field                      |
| --------------------------------------------------------------------- | -------------------------- |
| `scnPlaySkAnimEvent`, `scnGameplayTransitionEvent`, `scnUnmountEvent` | `performer`                |
| both `scnIKEvent`                                                     | `ikData.basic.performerId` |
| `scneventsSetAnimFeatureEvent`                                        | `actorId`                  |

The timeline shows **(Player)** on the events when the numbers are right.

### Load the animation

1. Open the **scnSceneResource** tab and expand `resouresReferences`.
2.  Add this file to `cinematicAnimSets`:

    ```
    base\animations\player\interactive_scene\player_male__transitions.anims
    ```
3. Add an entry to `cinematicAnimNames`, at the same position in the list. Put the full animation name in its `animationNames`:
   * Railing: `stand_rail_lean0__2h_on_rail__01__to__stand__2h_on_sides__01__turn0__01`
   * Chair: `sit_chair_lean180__2h_on_lap__01__to__stand__2h_on_sides__01__turn0__01`
4. Expand `playerActors` and open V. Add that position to `bodyCinematicAnimSets`. The first entry is 0.

The pasted event already has the right animation name, so leave it as it is.

The railing scene uses this file for both a male and a female V. The chair scene also loads `player_female__transitions.anims` from the same folder. [Adding animations](/broken/pages/15e73c21bb3eb5eed60facd4723454441b2617c5) explains these lists.

### End the pose

1. Open the `scneventsSocket` you kept. In its `osockStamp`, set `name` to 2 and `ordinal` to 0.
2. Right click the section node and pick **Add Event Socket**.
3. Add a second **UseWorkspot** node and link `Event0` to it.
4. Set `entityReference.reference` to `#player`.
5. In `paramsV1`, set `function` to `StopWorkspot`. Tick `isPlayer`, `instant` and `teleport`.
6. Link the section's `OnEnd` to the **End** node.
7. In the **Logic & Flow** tab, name the entry `wait_in` and the exit `wait_out`.

## 5. Fade, move the clock, fade back

Now open your quest phase.

<figure><img src="../../.gitbook/assets/wait-phase-graph.png" alt=""><figcaption><p>The finished quest phase in WolvenKit 10.0.0-beta.1. The right half is the fade, and the left half is step 6</p></figcaption></figure>

Three branches start from the same `Out`, the one your quest reaches when V should wait. The first starts the scene, the second is the fade, and the third is step 6.

**Start the scene when V is close:**

1. Add a **PauseCondition** with **No Template**. Set `condition` to a `questTriggerCondition`.
2. Set `triggerAreaRef` to `$/mod/#mymod_wait_area`, `type` to `IsInside` and `isPlayerActivator` to 1.
3. Add a **Scene** node and set the fields below.
4. Right click the Scene node and pick **Recalculate sockets**. It now has `wait_in` and `wait_out`.
5. Link the PauseCondition's `Out` to `wait_in`.

| Field                   | Value                               |
| ----------------------- | ----------------------------------- |
| `sceneFile`             | `mod\mymod\scenes\mymod_wait.scene` |
| `sceneLocation.type`    | `NodeRef`                           |
| `sceneLocation.nodeRef` | `$/mod/#mymod_wait_prompt`          |

{% hint style="warning" %}
Don't use a distance condition here. It never comes true when it measures to a marker or an AI Spot from your own sector.
{% endhint %}

**Add the fade:** these nodes go one after the other. RenderFxManager and TimeManager start empty, so click the yellow plus on their `type` first.

| Node                                              | Settings                               |
| ------------------------------------------------- | -------------------------------------- |
| **PauseCondition**, Fact Comparison               | `mymod_wait_taken` is `Greater` than 0 |
| **PauseCondition**, Realtime Delay                | 4 seconds, so you see V in the pose    |
| **RenderFxManager**, `questSetFadeInOut_NodeType` | `fadeIn` 0, `duration` 1               |
| **PauseCondition**, Realtime Delay                | 1 second, so the screen is dark        |
| **TimeManager**, `questSetTime_NodeType`          | `hours` 18, `minutes` 30               |
| **PauseCondition**, Realtime Delay                | `miliseconds` 500, `seconds` 0         |
| **FactsDBManager**, Set Fact (Exact)              | `mymod_wait_release` to 1              |

**Bring the picture back:**

1. Add a second **RenderFxManager** with `fadeIn` 1 and `duration` 1.5.
2. Link the Scene node's `wait_out` to it.
3. After it, set `mymod_wait_done` to 1.
4. Add a **PauseCondition** with the **Realtime Delay** template after the node that sets `mymod_wait_release`. Set it to 8 seconds and link it to the same RenderFxManager.

If the scene stops early, the 8 second wait brings the picture back.

{% hint style="warning" %}
Between the two fades, never wait for something the player has to do. They can't see anything.
{% endhint %}

You can also add the glitch the game shows when time passes. Add an **FXManager** node next to the first fade. Set its `effectName` to `fast_travel_glitch` and `isPlayer` to 1.

To move the clock by an amount, use `questShiftTime_NodeType` in the TimeManager node.

{% hint style="warning" %}
Don't link the rest of your quest here. It carries on from the CutControl node at step 6.
{% endhint %}

<details>

<summary>Show the JSON</summary>

**The first fade, the clock and the glitch**

```json
{
  "$type": "questRenderFxManagerNodeDefinition",
  "type": {
    "$type": "questSetFadeInOut_NodeType",
    "duration": 1,
    "fadeColor": { "$type": "Color", "Alpha": 0, "Blue": 0, "Green": 0, "Red": 0 },
    "fadeIn": 0
  }
}
```

```json
{
  "$type": "questTimeManagerNodeDefinition",
  "type": {
    "$type": "questSetTime_NodeType",
    "hours": 18,
    "minutes": 30,
    "seconds": 0,
    "source": "mymod_wait"
  }
}
```

```json
{
  "$type": "questFXManagerNodeDefinition",
  "type": {
    "$type": "questPlayFX_NodeType",
    "params": [
      {
        "$type": "questPlayFX_NodeTypeParams",
        "effectName": "fast_travel_glitch",
        "isPlayer": 1,
        "play": 1
      }
    ]
  }
}
```

</details>

<br>

## 6. Carry on when it's dark

Your quest moves on when it's dark, however the player waited. Some skip time from the menu or drive around instead. The prompt should then go away.

Add the third branch, off the same `Out`:

1. **PauseCondition** with **No Template**. Set `condition` to a `questLogicalCondition` and `operation` to `OR`.
2. Add two `questTimeCondition` entries to `conditions`. Set the `type` of both to a `questTimePeriod_ConditionType`.
3.  Select `begin` and `end` in the tree and type the `seconds`. They count from midnight:

    | Entry             | `begin` | `end` |
    | ----------------- | ------- | ----- |
    | 18:00 to midnight | 64800   | 86399 |
    | Midnight to 05:00 | 0       | 18000 |
4. **Condition** with the **Fact Comparison** template. Check that `mymod_wait_taken` is `Equal` to 1.
5. From `True`, add a **PauseCondition** that waits for `mymod_wait_done`. Then link it to a **CutControl** node.
6. From `False`, link straight to the same CutControl node.
7. Carry on with your quest from its `Out`. To close an objective here, use the **Journal** node's **Quest Entry** template.

If it's already dark when V gets here, your quest moves on at once.

The CutControl node switches off what's left. Drag a link from its `CutSource` to the `CutDestination` of these four:

* the PauseCondition that waits for V to be close
* the Scene node
* the PauseCondition that waits for `mymod_wait_taken`
* the 8 second PauseCondition

{% hint style="success" %}
**Checkpoint:** make a save in the morning, then lean on the railing. The screen fades and comes back at 18:30, with V standing. Draw your gun: it comes up and shoots.

Load your save and skip to the evening from the menu. The prompt goes away and your quest moves on.
{% endhint %}

## Troubleshooting

| Symptom                                      | Cause                                                                                                          |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| The prompt follows V around                  | `mode` is still `attachToScreen` (step 2)                                                                      |
| The prompt never shows                       | V isn't inside the area: check its height and its **Node Ref** (step 1). Or your sector isn't **AlwaysLoaded** |
| The prompt has a title but no words          | The option has no **LocString ID** from the game or from your own files (step 2)                               |
| A dark mark shows above the prompt           | `displayNameOverride` is empty (step 2)                                                                        |
| V stands inside the railing, or away from it | Move the AI Spot. Its position is where V's feet go                                                            |
| V gets up without an animation               | The `.anims` file, the animation name and V's `bodyCinematicAnimSets` don't match (step 4)                     |
| V's gun stays lowered                        | An event from step 4 is missing, or has the wrong number for V                                                 |
| The screen stays black                       | Nothing links to the second RenderFxManager (step 5)                                                           |

## Known limitations

* If V can use the spot again later, set the three facts back to 0 first.
