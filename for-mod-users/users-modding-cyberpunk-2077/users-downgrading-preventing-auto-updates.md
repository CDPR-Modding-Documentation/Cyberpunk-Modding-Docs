---
description: Only update once all frameworks are stable!
---

# Downgrading / Preventing Auto-Updates

{% hint style="info" %}
Things fall down when you let go of them, and mods break whenever a game updates. That is due to [framework compatibility](../../for-mod-creators-theory/core-mods-explained/).

**Always make sure that your framework mods are up-to-date.**

You should generally wait with updating to the latest game version until all mods are up-to-date. If it's too late for that, you can try [downgrading](users-downgrading-preventing-auto-updates.md#downgrading) Cyberpunk, or wait until the frameworks update.
{% endhint %}

## Preventing the game from auto-updating

### GOG Galaxy

In GOG Galaxy, this can be done as a global setting — you disable auto-update for all of your games — or as a per-game option for some games like Cyberpunk 2077.

#### Only disable updates for CP2077

Open the GOG Galaxy page for Cyberpunk 2077 and click the <img src="../../.gitbook/assets/image (359).png" alt="manage icon" data-size="line">manage icon next to the big play button, then `Manage installation` and `Configure...`\
Disable the `Automatically update to the newest version` checkbox. Optionally, select the game patch you want to play on here.\
\\

<figure><img src="../../.gitbook/assets/image (360).png" alt=""><figcaption></figcaption></figure>

#### Globally disable updates

Open the settings and select the entry `Game features` in the sidebar, then uncheck the box for `Auto-update games`.

<figure><img src="../../.gitbook/assets/gog-auto-update.png" alt=""><figcaption></figcaption></figure>

### Epic

In the EPIC launcher, this is a global setting — you can only disable auto-update for all of your games.

Open the settings menu and scroll down to `MANAGE GAMES`, then disable auto-updates.

<figure><img src="../../.gitbook/assets/epic-auto-update.png" alt=""><figcaption></figcaption></figure>

### Steam

Steam has no switch that turns updates off for good, but it can wait until you start the game: right-click Cyberpunk 2077 in your library, then go to `Properties` -> `Updates` and set `Automatic Updates` to `Wait until I launch the game` ([all update settings](https://steamvaults.org/blog/steam-automatic-update-schedule-control#auto-update)).

The game will still update when you press Play. To stay on your version, you need to forbid Steam from writing to a specific file on disk. Here's how:

1. Find the `steamapps` folder (:
   1. Right-click on Cyberpunk 2077 in your Steam Library and select **`Properties`**
   2. On the side bar, click on **`Local Files`**
   3. Select **`Browse`**. This will take you to Cyberpunk's install directory, which is **inside** the folder we want (e.g. `C:\Steam\steamapps\common\Cyberpunk 2077`)
   4. Navigate two levels up (in windows explorer this is done by clicking the up arrow at the top left of the window, next to the file path, or by using the shortcut Alt + Up Arrow Key)
2. Find the file `appmanifest_1091500.acf`
3. Set the file to read-only:
   1. Right-click on the file and select Properties
   2. At the bottom of the dialogue, check the Read-only box

![](<../../.gitbook/assets/image (41).png>)

{% hint style="info" %}
As long as Steam can't write to this file, it can't update Cyberpunk. Once you are ready to update, simply uncheck the Read-only checkbox again.

Don't forget to deactivate it again later!
{% endhint %}

## Downgrading

### GOG

1. [Disable auto-updates](users-downgrading-preventing-auto-updates.md#gog)
2. Head to the Cyberpunk game detail page
3. Find the settings button next to the Play button
4. Select `Manage Installation` -> `Configure…`
5. Select the game version

<figure><img src="../../.gitbook/assets/gog-select-game-version.png" alt=""><figcaption></figcaption></figure>

### Epic

Sorry, choomba, you're fucked. No downgrading possible.

### Steam

Since 2.2, Steam supports downgrading to certain versions, like 1.63 legacy and recent 2.xx versions.

Right-click on the game in your Steam library and select Properties, then go into the 'Game Versions & Betas' section:

<figure><img src="../../.gitbook/assets/2026.12.09-20.27.34.967_steamwebhelper.png" alt=""><figcaption></figcaption></figure>

For downgrading to other versions, see the expandable box below.

<details>

<summary>Using steamdb to attempt to download a previous depot</summary>

Longer instructions can be found [in this MakeUseOf guide](https://www.makeuseof.com/how-to-downgrade-steam-games/), but the condensed version (courtesy of our lovely Discord community) goes as follows:\
\
First [turn autoupdate off for Steam](users-downgrading-preventing-auto-updates.md#preventing-the-game-from-auto-updating) _**now**_ so that you don't forget to do it later. We'll wait.\
\
Here are the version-specific commands that you need to run. If you can't find your version on the list, check [here](https://steamdb.info/depot/1091501/history/) (Base Game) and [here](https://steamdb.info/depot/2138330/history/) (Phantom Liberty), and find the new Manifest ID tag.

**Patch 2.5:**

* Base Game: `download_depot 1091500 1091501 2461377369266892508`
* Phantom Liberty: `download_depot 2138330 2138330 8416081049196797989`
* REDmod: `download_depot 1091500 2060310 7872927946552005569`

**Patch 2.31:**

* Base Game: `download_depot 1091500 1091501 3389237510439361019`
* Phantom Liberty: `download_depot 2138330 2138330 1003893636455474164`
* REDmod: `download_depot 1091500 2060310 2810178366748735393`

**Patch 2.3:**

* Base Game: `download_depot 1091500 1091501 6814019010317238099`
* Phantom Liberty: `download_depot 2138330 2138330 2681614462109514084`
* REDmod: `download_depot 1091500 2060310 6234713401507336211`

Now, we do the thing:

1. Open Steam
2. Press `Win+R`
3. Type `steam://open/console` to get into the Steam console
4. In the console, enter the command above for the Base Game to start the download (it'll be the entire 60 GB so be prepared)
5. After the game finishes downloading, go to the installation location listed in the console, and copy either just the changed files (you can view the manifest for the new version) or the whole thing over your game directory to overwrite the new changes.
6. If you have the Phantom Liberty DLC, you will need to repeat the steps 4 and 5 again for the Phantom Liberty code above
7. And again for REDmod if you want REDmod support

This should leave you with the correct previous game version. You can right-click `Cyberpunk2077.exe` to verify the versions in Properties > Details.

You might still need to do a script cache reset or other cleanup before the game starts up nice, so head on over to [those instructions](../user-guide-troubleshooting/#troubleshooting-after-an-update) if need be.

</details>
