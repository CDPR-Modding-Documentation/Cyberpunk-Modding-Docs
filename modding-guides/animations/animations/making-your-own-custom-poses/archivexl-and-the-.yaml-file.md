# ArchiveXL and the .yaml file

Alright! You've exported the poses back into Wolvenkit, now we will navigate to "New File", as we did before, and add a TweakDB and an ArchiveXL file. The ArchiveXL file will be named already, according to your file structure, you cane keep it that way, however, the yaml file will be untitled.

Name it to something UNIQUE (for example for mine, I choose "Hound\_Tutorialposesetc", or something similar, but starting with the same naming configuration of the project.&#x20;

#### ArchiveXL

Let's focus on the ArchiveXL File, first. \
This is what needs to be written there:

```
animations:
  - entity: photomode_ma.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pma.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_man_average.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pma.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_masc1.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pma.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_masc2.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pma.anims

localization:
  onscreens:
    en-us: hound_tutorial_poses\animations\houndtutorialposes\localization.json

```

The paths that you need to copy paste into this are found right here:\
&#x20;![](../../../../.gitbook/assets/poses_pathingofjsonetc.png)

If you right click the json-file, you can just copy relative path, and paste it into that field in Notepad++, which will look just like the one written in the code above: hound\_tutorial\_poses\animations\houndtutorialposes\localization.json

Do the same with the pma.anims file: hound\_tutorial\_poses\animations\houndtutorialposes\pma.anims

The rest, meaning the entity, can stay the same.

Save this, and your ArchiveXl File is done! Leave it where Wolvenkit dropped it in your Folder, and move on to the yaml file.

Did you make poses for FemV, too? the process is the exact same!:

```
animations:
  - entity: photomode_wa.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pwa.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_woman_average.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pwa.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_fem1.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pwa.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_fem2.ent
    set: hound_tutorial_poses\animations\houndtutorialposes\pwa.anims

localization:
  onscreens:
    en-us: hound_tutorial_poses\animations\houndtutorialposes\localization.json

```

Here is an example ArchiveXL:

```
animations:
  - entity: photomode_ma.ent
    set: hound_old_v_poses\animations\houndoldvposes\pma.anims

  - entity: photomode_wa.ent
    set: hound_old_v_poses\animations\houndoldvposes\pwa.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_man_average.ent
    set: hound_old_v_poses\animations\houndoldvposes\pma.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_masc1.ent
    set: hound_old_v_poses\animations\houndoldvposes\pma.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_masc2.ent
    set: hound_old_v_poses\animations\houndoldvposes\pma.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_woman_average.ent
    set: hound_old_v_poses\animations\houndoldvposes\pwa.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_fem1.ent
    set: hound_old_v_poses\animations\houndoldvposes\pwa.anims

  - entity: base\characters\entities\photomode_replacer\photomode_npc_npv_fem2.ent
    set: hound_old_v_poses\animations\houndoldvposes\pwa.anims

localization:
  onscreens:
    en-us: hound_old_v_poses\animations\houndoldvposes\localization.json
```

#### Yaml

The yaml file will be the same base for all poses, so for our TutorialPose, it will be:

```
PhotoModePoseCategories.hound_tutorial_poses_male:
  $base: PhotoModePoseCategories.idleCategory
  categoryName: PhotoModePoseCategories.hound_tutorial_poses_male
  displayName: UI-Photomode-hound-tutorial-poses

photo_mode.character.poseCategories:
  - !append-once PhotoModePoseCategories.hound_tutorial_poses_male

PhotoModePoses.hound_tutorial_poses_tutorialpose_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: TutorialPose
  animationTime: 0
  category: PhotoModePoseCategories.hound_tutorial_poses_male
  displayName: TutorialPose

photo_mode.character.malePoses:
  - !append-once PhotoModePoses.hound_tutorial_poses_tutorialpose_male

```

```
PhotoModePoseCategories.hound_tutorial_poses_female:
  $base: PhotoModePoseCategories.idleCategory
  categoryName: PhotoModePoseCategories.hound_tutorial_poses_female
  displayName: UI-Photomode-hound-tutorial-poses

photo_mode.character.poseCategories:
  - !append-once PhotoModePoseCategories.hound_tutorial_poses_female

PhotoModePoses.hound_tutorial_poses_tutorialpose_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: TutorialPose
  animationTime: 0
  category: PhotoModePoseCategories.hound_tutorial_poses_female
  displayName: TutorialPose

photo_mode.character.femalePoses:
  - !append-once PhotoModePoses.hound_tutorial_poses_tutorialpose_female


```

You likely already recognised some of the naming conventions there, such as the UI-Photomode-hound-tutorial-poses from the json file, right? yeah.

Note the "acceptedWeaponConfig". It is set to POSE\_HIDE\_WEAPON, because our pose doesn't call upon a weapon. If you'd want to swap that to a weapon, such as a handgun, the configuration would be "POSE\_WEAPON\_HANDGUN".

The animationTime is 0, because it is a static pose.

#### NPCs

If you want to make your poses avaliable for the NPCs in Photomode, you'll have to add a little something in the yaml file

```
PhotoModePoseCategories.hound_tutorial_poses_male:
  $base: PhotoModePoseCategories.idleCategory
  categoryName: PhotoModePoseCategories.hound_tutorial_poses_male
  displayName: UI-Photomode-hound-tutorial-poses

photo_mode.character.poseCategories:
  - !append-once PhotoModePoseCategories.hound_tutorial_poses_male

PhotoModePoses.hound_tutorial_poses_tutorialpose_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: TutorialPose
  animationTime: 0
  category: PhotoModePoseCategories.hound_tutorial_poses_male
  displayName: TutorialPose

photo_mode.character.malePoses: &HoundTutorialPosesMale
  - !append-once PhotoModePoses.hound_tutorial_poses_tutorialpose_male

photo_mode.character.aymericPoses: *HoundTutorialPosesMale
photo_mode.character.dantePoses: *HoundTutorialPosesMale
photo_mode.character.dinoPoses: *HoundTutorialPosesMale
photo_mode.character.dumdumPoses: *HoundTutorialPosesMale
photo_mode.character.garryPoses: *HoundTutorialPosesMale
photo_mode.character.goroPoses: *HoundTutorialPosesMale
photo_mode.character.altjohnnyPoses: *HoundTutorialPosesMale
photo_mode.character.johnnyNPCPoses: *HoundTutorialPosesMale
photo_mode.character.johnnyPoses: *HoundTutorialPosesMale
photo_mode.character.kerryPoses: *HoundTutorialPosesMale
photo_mode.character.muamarPoses: *HoundTutorialPosesMale
photo_mode.character.sebastianPoses: *HoundTutorialPosesMale
photo_mode.character.viktorPoses: *HoundTutorialPosesMale
photo_mode.character.wadePoses: *HoundTutorialPosesMale

```

```
PhotoModePoseCategories.hound_tutorial_poses_female:
  $base: PhotoModePoseCategories.idleCategory
  categoryName: PhotoModePoseCategories.hound_tutorial_poses_female
  displayName: UI-Photomode-hound-tutorial-poses

photo_mode.character.poseCategories:
  - !append-once PhotoModePoseCategories.hound_tutorial_poses_female

PhotoModePoses.hound_tutorial_poses_tutorialpose_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: TutorialPose
  animationTime: 0
  category: PhotoModePoseCategories.hound_tutorial_poses_female
  displayName: TutorialPose

photo_mode.character.femalePoses: &HoundTutorialPosesFemale
  - !append-once PhotoModePoses.hound_tutorial_poses_tutorialpose_female

photo_mode.character.alexPoses: *HoundTutorialPosesFemale
photo_mode.character.altPoses: *HoundTutorialPosesFemale
photo_mode.character.aurorePoses: *HoundTutorialPosesFemale
photo_mode.character.bluemoonPoses: *HoundTutorialPosesFemale
photo_mode.character.cheriPoses: *HoundTutorialPosesFemale
photo_mode.character.clairePoses: *HoundTutorialPosesFemale
photo_mode.character.dakotaPoses: *HoundTutorialPosesFemale
photo_mode.character.evelynPoses: *HoundTutorialPosesFemale
photo_mode.character.hanakoPoses: *HoundTutorialPosesFemale
photo_mode.character.jessePoses: *HoundTutorialPosesFemale
photo_mode.character.judyPoses: *HoundTutorialPosesFemale
photo_mode.character.lanaPoses: *HoundTutorialPosesFemale
photo_mode.character.linaPoses: *HoundTutorialPosesFemale
photo_mode.character.lizzyPoses: *HoundTutorialPosesFemale
photo_mode.character.meredithPoses: *HoundTutorialPosesFemale
photo_mode.character.mistyPoses: *HoundTutorialPosesFemale
photo_mode.character.myersPoses: *HoundTutorialPosesFemale
photo_mode.character.panamPoses: *HoundTutorialPosesFemale
photo_mode.character.purpleforcePoses: *HoundTutorialPosesFemale
photo_mode.character.rachelPoses: *HoundTutorialPosesFemale
photo_mode.character.redmenacePoses: *HoundTutorialPosesFemale
photo_mode.character.reginaPoses: *HoundTutorialPosesFemale
photo_mode.character.ritaPoses: *HoundTutorialPosesFemale
photo_mode.character.rogueoldPoses: *HoundTutorialPosesFemale
photo_mode.character.roguePoses: *HoundTutorialPosesFemale
photo_mode.character.rogueyoungPoses: *HoundTutorialPosesFemale
photo_mode.character.soMiPoses: *HoundTutorialPosesFemale
photo_mode.character.songbirdPoses: *HoundTutorialPosesFemale
photo_mode.character.stellaPoses: *HoundTutorialPosesFemale
photo_mode.character.wakakoPoses: *HoundTutorialPosesFemale

```

Aaaand you guessed correctly. You'll have to do this for each pose.

#### Example Yaml

As example, here is the completed yaml file for my Old-V-Poses:

```
PhotoModePoseCategories.hound_old_v_poses_female:
  $base: PhotoModePoseCategories.idleCategory
  categoryName: PhotoModePoseCategories.hound_old_v_poses_female
  displayName: UI-Photomode-hound-old-v-poses

PhotoModePoseCategories.hound_old_v_poses_male:
  $base: PhotoModePoseCategories.idleCategory
  categoryName: PhotoModePoseCategories.hound_old_v_poses_male
  displayName: UI-Photomode-hound-old-v-poses

photo_mode.character.poseCategories:
  - !append-once PhotoModePoseCategories.hound_old_v_poses_female
  - !append-once PhotoModePoseCategories.hound_old_v_poses_male

PhotoModePoses.hound_old_v_poses_fellasleepinchair_baked_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: FellAsleepInChair_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_male
  displayName: FellAsleepInChair

PhotoModePoses.hound_old_v_poses_getoffmylawn_baked_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: GetOffMyLawn_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_male
  displayName: GetOffMyLawn

PhotoModePoses.hound_old_v_poses_owmybackhurts_baked_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: OwMyBackHurts_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_male
  displayName: OwMyBackHurts

PhotoModePoses.hound_old_v_poses_standingfancy_baked_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: StandingFancy_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_male
  displayName: StandingFancy

PhotoModePoses.hound_old_v_poses_walking_baked_male:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: Walking_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_male
  displayName: Walking

PhotoModePoses.hound_old_v_poses_fellasleepinchair_baked_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: FellAsleepInChair_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_female
  displayName: FellAsleepInChair

PhotoModePoses.hound_old_v_poses_getoffmylawn_baked_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: GetOffMyLawn_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_female
  displayName: GetOffMyLawn

PhotoModePoses.hound_old_v_poses_owmybackhurts_baked_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: OwMyBackHurts_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_female
  displayName: OwMyBackHurts

PhotoModePoses.hound_old_v_poses_standingfancy_baked_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: StandingFancy_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_female
  displayName: StandingFancy

PhotoModePoses.hound_old_v_poses_walking_baked_female:
  $base: PhotoModePoses.idle_stand_01
  acceptedWeaponConfig: POSE_HIDE_WEAPON
  animationName: Walking_baked
  animationTime: 0
  category: PhotoModePoseCategories.hound_old_v_poses_female
  displayName: Walking

photo_mode.character.malePoses:
  - !append-once PhotoModePoses.hound_old_v_poses_fellasleepinchair_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_getoffmylawn_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_owmybackhurts_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_standingfancy_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_walking_baked_male

photo_mode.character.femalePoses:
  - !append-once PhotoModePoses.hound_old_v_poses_fellasleepinchair_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_getoffmylawn_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_owmybackhurts_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_standingfancy_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_walking_baked_female

photo_mode.character.malePoses: &HoundOldVPosesMale
  - !append-once PhotoModePoses.hound_old_v_poses_fellasleepinchair_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_getoffmylawn_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_owmybackhurts_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_standingfancy_baked_male
  - !append-once PhotoModePoses.hound_old_v_poses_walking_baked_male

photo_mode.character.femalePoses: &HoundOldVPosesFemale
  - !append-once PhotoModePoses.hound_old_v_poses_fellasleepinchair_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_getoffmylawn_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_owmybackhurts_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_standingfancy_baked_female
  - !append-once PhotoModePoses.hound_old_v_poses_walking_baked_female

photo_mode.character.aymericPoses: *HoundOldVPosesMale
photo_mode.character.dantePoses: *HoundOldVPosesMale
photo_mode.character.dinoPoses: *HoundOldVPosesMale
photo_mode.character.dumdumPoses: *HoundOldVPosesMale
photo_mode.character.garryPoses: *HoundOldVPosesMale
photo_mode.character.goroPoses: *HoundOldVPosesMale
photo_mode.character.altjohnnyPoses: *HoundOldVPosesMale
photo_mode.character.johnnyNPCPoses: *HoundOldVPosesMale
photo_mode.character.johnnyPoses: *HoundOldVPosesMale
photo_mode.character.kerryPoses: *HoundOldVPosesMale
photo_mode.character.muamarPoses: *HoundOldVPosesMale
photo_mode.character.sebastianPoses: *HoundOldVPosesMale
photo_mode.character.viktorPoses: *HoundOldVPosesMale
photo_mode.character.wadePoses: *HoundOldVPosesMale

photo_mode.character.alexPoses: *HoundOldVPosesFemale
photo_mode.character.altPoses: *HoundOldVPosesFemale
photo_mode.character.aurorePoses: *HoundOldVPosesFemale
photo_mode.character.bluemoonPoses: *HoundOldVPosesFemale
photo_mode.character.cheriPoses: *HoundOldVPosesFemale
photo_mode.character.clairePoses: *HoundOldVPosesFemale
photo_mode.character.dakotaPoses: *HoundOldVPosesFemale
photo_mode.character.evelynPoses: *HoundOldVPosesFemale
photo_mode.character.hanakoPoses: *HoundOldVPosesFemale
photo_mode.character.jessePoses: *HoundOldVPosesFemale
photo_mode.character.judyPoses: *HoundOldVPosesFemale
photo_mode.character.lanaPoses: *HoundOldVPosesFemale
photo_mode.character.linaPoses: *HoundOldVPosesFemale
photo_mode.character.lizzyPoses: *HoundOldVPosesFemale
photo_mode.character.meredithPoses: *HoundOldVPosesFemale
photo_mode.character.mistyPoses: *HoundOldVPosesFemale
photo_mode.character.myersPoses: *HoundOldVPosesFemale
photo_mode.character.panamPoses: *HoundOldVPosesFemale
photo_mode.character.purpleforcePoses: *HoundOldVPosesFemale
photo_mode.character.rachelPoses: *HoundOldVPosesFemale
photo_mode.character.redmenacePoses: *HoundOldVPosesFemale
photo_mode.character.reginaPoses: *HoundOldVPosesFemale
photo_mode.character.ritaPoses: *HoundOldVPosesFemale
photo_mode.character.rogueoldPoses: *HoundOldVPosesFemale
photo_mode.character.roguePoses: *HoundOldVPosesFemale
photo_mode.character.rogueyoungPoses: *HoundOldVPosesFemale
photo_mode.character.soMiPoses: *HoundOldVPosesFemale
photo_mode.character.songbirdPoses: *HoundOldVPosesFemale
photo_mode.character.stellaPoses: *HoundOldVPosesFemale
photo_mode.character.wakakoPoses: *HoundOldVPosesFemale
```

~~You'll note the \_baked behind each pose name, right? That's because I created them on the IK-rig. If you keyframed them in the armature file, they will be named just like your action name.~~

Alright. That's it. Time to write the yaml code for every single pose-

\
UNLESS

#### Yaml Script Writer

My dear friend Julia has written a script, that she will upload to nexus and github, to write the yaml file FOR you, so no typos sneak in! Or... you know... \
Writing a yaml for 30+ poses is just no fun. The script will even let you set the acceptedWeaponConfig easily via a drop-down menu! Click here for the detailed walkthrough on how to use it: click

#### Pack the Project

OKAY NOW. Nothing else to do but:&#x20;

Build. Pack Project. Install and Launch.&#x20;

<figure><img src="../../../../.gitbook/assets/poses_buildpackinstallandlaunch.png" alt=""><figcaption></figcaption></figure>

Test your freshly made Pose!
