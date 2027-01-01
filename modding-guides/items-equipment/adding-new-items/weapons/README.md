---
description: Adding weapons
---

# ItemAdditions: Weapons

## Summary

**Published: July 08. 2023 by** [mana vortex](https://app.gitbook.com/u/NfZBoxGegfUqB33J9HXuCs6PVaC3 "mention")\
**Last documented update: Feb 07 2024 by @manavortex**

This guide will teach you how to create your own weapon with Wolvenkit's weapon generator.

#### Wait, this is not what I want!

* For a step-by-step guide with examples on how to recolour a weapon, check [standalone-weapon-appearance.md](standalone-weapon-appearance.md "mention")
* For a much more detailed step-by-step guide, check [new-iconic-weapon-step-by-step.md](new-iconic-weapon-step-by-step.md "mention")
* For an overview of weapon files, check [weapons.md](../../../../for-mod-creators-theory/references-lists-and-overviews/equipment/weapons.md "mention")
* For an overview of weapon properties, check [cheat-sheet-weapon-basestats.md](../../../../for-mod-creators-theory/references-lists-and-overviews/cheat-sheet-tweak-ids/weapons/cheat-sheet-weapon-basestats.md "mention")
* For an overview of weapon audio profiles, check [cheat-sheet-weapon-audio.md](../../../../for-mod-creators-theory/references-lists-and-overviews/cheat-sheet-tweak-ids/weapons/cheat-sheet-weapon-audio.md "mention")

## **Prerequisites**

* [ ] You know how to read

## Step 1: Run the weapon generator

From Jan 01 2027, [Wolvenkit Nightly](https://github.com/WolvenKit/WolvenKit-nightly-releases/releases) includes a [generator for ArchiveXL weapons](https://wiki.redmodding.org/wolvenkit/wolvenkit-app/editor/generators/weapon-archivexl). At the time of writing this (also Jan 1 2027), it has not been included in a stable release.

Find the generator under File -> Generate new... -> Weapon (ArchiveXL). If you need help filling out the fields, check the [red wiki](https://wiki.redmodding.org/wolvenkit/wolvenkit-app/editor/generators/weapon-archivexl).&#x20;

## Step 2 (optional): Understanding what just happened

{% hint style="info" %}
You do not need to understand the structure to create your own weapon. However, doing so will help you in the long run, and make troubleshooting easier.
{% endhint %}

The file structure follows the same schema as equipment items under [archive-xl-item-structure-explained.md](../archive-xl-item-structure-explained.md "mention"), with the exception that a weapon `.yaml` links directly to the `.app` file via tag (see [#factory-.app-instead-of-root\_entity](weapons.md#factory-.app-instead-of-root_entity "mention")).

## Step 3: Customize the colours

To create a custom colour variant, check the [standalone-weapon-appearance.md](standalone-weapon-appearance.md "mention") guide. You do not need to custompath any `.app`, `.ent`, or `.mesh` files.

To learn more about material editing, you can follow the links in this guide.

## Step 4: Custom meshes

You can now overwrite the weapon's meshes with your own 3d data.&#x20;

### 4.1 Exporting to Blender

When exporting an existing weapon mesh for your custom weapon, make sure to **uncheck LOD Filter** — the lower LOD mesh is used for calculating the hitbox.

<details>

<summary>Click for detes</summary>

{% hint style="info" %}
This is especially important if you add a melee weapon of a different size than the original: if you only replace LOD 1, there will be a separate, invisible hit box that does not align with your new weapon.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/2023-07-12 12_00_41-Export Tool.png" alt=""><figcaption><p>Mesh export LOD Filter</p></figcaption></figure>

In Blender, put your custom mesh in both LODs.

{% hint style="info" %}
If your weapon is significantly bigger than the original one, you'll notice that the hitbox won't auto-scale with your mesh. If you know how to solve this problem or want to brainstorm, hit up **`@Mx_OrcBoi`** on Discord!
{% endhint %}

</details>

## Step 5: Fine-tuning weapon behaviour

Check [#step-6-the-personal-touch](new-iconic-weapon-step-by-step.md#step-6-the-personal-touch "mention")

## Your own HUD icons

To make your own HUD icons for the lower right corner, check [here](../../../custom-icons-and-ui/your-own-hud-icons.md).

## Weapon Audio

You can change which weapon audio preset your custom iron uses by changing the following property in the `.yaml` (see a list under [cheat-sheet-weapon-audio.md](../../../../for-mod-creators-theory/references-lists-and-overviews/cheat-sheet-tweak-ids/weapons/cheat-sheet-weapon-audio.md "mention")):

<pre class="language-yaml"><code class="lang-yaml"><strong># for guns etc
</strong>weaponAudio: wea_set_achilles

# for melee weapons
audioWeaponConfiguration: audio_melee_metadata_katana
</code></pre>

## Custom projectiles

If your base weapon is throwable, the generator will add a custom projectile .ent and .app for you. Otherwise, check [here](throwing-weapons-projectiles.md) for how to have custom projectiles.

## Troubleshooting

Please check the troubleshooting section under [weapons.md](weapons.md "mention") for details.
