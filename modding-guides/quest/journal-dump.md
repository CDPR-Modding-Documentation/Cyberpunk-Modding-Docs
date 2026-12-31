---
description: dumps from the game's journal database from game v2.51
---

# Journal Dump

These dumps export everything from the game's journal for contacts (text messages), onscreens (files, emails, tutorials, etc.), and quests.

## How To Use These Files?

The journal is the database the game uses to track almost everything as you play the game, such as the progress of the quests you're doing or have completed, the shards you have collected, and what messages you've received. Each entry in the journal has a unique hash which you can use to determine the status of that specific entry.

For scripting purposes, you can use this to create scripts that will do something until a specific journal entry has a specific state (for example, create a mod to do something when the player completes a specific quest). For more information about this, [look here](https://wiki.redmodding.org/scripting-cyberpunk/scripting/game-systems/journal).

## Dumps

{% file src="../../.gitbook/assets/contacts dump v2.51.json" %}

{% file src="../../.gitbook/assets/onscreens dump v2.51.json" %}

{% file src="../../.gitbook/assets/quests dump v2.51.json" %}

