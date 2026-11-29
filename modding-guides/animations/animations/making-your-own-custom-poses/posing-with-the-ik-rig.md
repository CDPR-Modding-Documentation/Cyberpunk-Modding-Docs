# Posing with the IK-Rig

An IK-Rig is a wonderful thing, it lets you move multiple parts of a body at the same time, such as when you move the foot up, it will move the knee up, too.

#### Setting up the IK-Rig

You got V's mesh in the file, now we create the Rig. For this, you need Rigify. Head to Edit, Preferences and Addons, then navigate to Rigify and enable it.

<figure><img src="../../../../.gitbook/assets/poses_findingrigify.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/poses_settinguptherig.png" alt=""><figcaption></figcaption></figure>

Click Generate Rig and watch it happen.

#### Time to Pose

Select the newly generated rig, so that it lights up as orange, and in the rig setup panel, hide Face, and all FK, as well as the root. And while you are there, click "in front" again. If the armature (man\_base\_rig) annoys you, click it, and untick in front on it. \
![](../../../../.gitbook/assets/poses_hidethefk.png)

Okay, NOW. Let's get to Posing!\
Click back onto the newly generated rig (man\_base\_rig\_rig), so that it lights up in orange and navigate to Pose-Mode! (Or click ctrl + tab). This is what you should see now. You will notice I already put my Blender Add-on back to Animation, which you should do, too:\
![](../../../../.gitbook/assets/poses_posemodefinally.png)\
See that little + icon I highlighted? Click it and name your pose (also known as your "action")\
For the sake of this tutorial, I'm going to go with "TutorialPose".

Here is a little video of how it moves:

{% embed url="https://youtu.be/UZ3Cn-0jpK4" %}

Some parts of the rig should only be rotated, others can be rotated and moved, try it out! Grab that big yellow box around V's hips and move it up and down, make him jump.\
In this tutorial I will just simply move one leg and one arm, like so:

<figure><img src="../../../../.gitbook/assets/poses_movedhislegup.png" alt=""><figcaption></figcaption></figure>

#### Keyframing (and Baking)

Now, the pose is finished, and we will need to keyframe it, press A on your keyboard so the entire rig lights up in light-blue, and then press I, or simply press "insert keyframe" and click "OK" in the next pop up

<figure><img src="../../../../.gitbook/assets/poses_timetokeyframe.png" alt=""><figcaption></figcaption></figure>

<img src="../../../../.gitbook/assets/poses_from0to1keyframing.png" alt="" data-size="original">

See that little yellow dot? That's your first keyframe. Move the blue bar from 0 to 1, and repeat the keyframing.

IF you posed on the armature, you are done, and can export, or make more poses the same way, for the IK rig, continue reading

The next step is baking it to Cyberpunk. With everything still selected, click bake to cyberpunk.\
![](../../../../.gitbook/assets/poses_donekeyframing.png)

Click "okay" in the next pop-up.\
![](../../../../.gitbook/assets/poses_bakeit.png)

This will create a new "TutorialPose\_baked". \
If you want to create another pose, click the + sign on clips again, and repeat the process.
