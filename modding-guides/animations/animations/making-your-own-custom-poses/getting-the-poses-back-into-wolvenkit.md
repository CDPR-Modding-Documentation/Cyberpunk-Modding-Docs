# Getting the Poses back into Wolvenkit

The Process of getting your finished poses back into Wolvenkit is the same, although for the IK rig one, make sure you have man\_base\_rig selected before attempting to export (NOT the rig-rig).&#x20;

Navigate to File, export and Cyberpunk GLB

<figure><img src="../../../../.gitbook/assets/poses_howexport.png" alt=""><figcaption></figcaption></figure>

In the next popup, navigate back to where your project is, into the source folder, raw, and then to your pma.anims.glb file. \
Make sure that you select animations on the right side, click the glb file once, and overwrite it.\
![](../../../../.gitbook/assets/poses_populatingtheglbfile.png)

If you made more than 1 action/pose, they all will show up there. If you made poses for fem V, do the same thing but overwrite the pwa.glb file you should have.&#x20;

\
Once Blender is done exporting, you can go back to your Wolvenkit project.

Right click the pma.glb file, import, and import with default settings.

<figure><img src="../../../../.gitbook/assets/poses_itworked.png" alt=""><figcaption></figcaption></figure>

Look at that! They are all in there now!

One more thing!

Double click the pma.anims (and pwa.anims, and any anims file you have) and open the animation tab, and then do this:

<figure><img src="../../../../.gitbook/assets/grafik (10).png" alt=""><figcaption></figcaption></figure>

Click on these, and in the animBuffer section, scroll down to "NumTracks", click in it and change 13 to 0. This is to fix jittering when you use the "Look At" function in Photomode. Save and close the file.

You may now proceed to the next step.
