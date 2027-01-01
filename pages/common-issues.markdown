---
layout: page
permalink: /common-issues
title: Common Issues
nav_order: 5
---

### ⏳ Long Running Tasks

If you have animations with large numbers of armature bones being animated in them, then expect long run times on the
ArmatureLink module as it will have to re-write them all.
TLDR: If its still showing as processing and you can see disk activity, then it is not hung as it may appear to be,
just let it run, and come back to it in a few minutes

### Actually Hung Tasks

If you ever do have do run into a fully hung task run (most common occurrence cause so far is having multiple DSUs with
no modules in them), then is is important that you **CLOSE** the unity project window.\
Do **NOT** try and exit play mode as doing so risks causing corruptions to your avatar.\
Once you have closed the project open it again, you will get this prompt

<div align="left">
  <img src="/assets/images/common-issues/unity-re-open-error.PNG" alt="unity-re-open-error">
</div>
Click the 'Close' option and then reopen the project once more. This will get you back to how things were before the
error occurred.

### Custom Base Animator Not Working

If your custom base animator set in the `Advanced Settings` section, is not loading in as expected,

<div align="left">
  <img src="/assets/images/common-issues/aas-base-controller.PNG" alt="aas-base-controller">
</div>

ensure you have pressed the `Create Controller` followed by the `Attach created Override to Avatar` buttons under the
`Advanced Settings` section of your the CVR Avatar Component

<div align="left">
  <img src="/assets/images/common-issues/aas-base-controller-create-attach.PNG" alt="aas-base-controller-create-attach">
</div>

{: .info-no-title }

> <img src="/assets/images/icons/info.512x512.png" alt="warning" width="25" height="25"> \
> It is not recommended to inject a base animator this way as you will have to manually add new features that come
> with updated CCKs to your controller by hand.\
> The best way to add in custom layers is via use of a DSU with a FullController Module

### Legacy MagicaCloth 2 scripts

In CVRFury 0.259.1-alpha, the Module Installer Core handles restoring MagicaCloth 2 settings during avatar builds.
If you see an error mentioning `CVRFuryMagicaCloth2Config.cs` after upgrading, check that
`CVRFuryModuleInstaller_Core.cs` is version 0.60.0 or later in `NVH → CVRFury → Tool Setup → App Components`.

After Unity reloads with the updated installer, CVRFury moves the unused legacy `CVRFuryMagicaCloth2Config.cs` and
`CVRFuryMagicaCloth2ConfigEditor.cs` files to the Trash and clears their scripting define symbols for the active build
target. If a scene, prefab, or asset still references the backup component, CVRFury keeps the scripts and logs a warning
in the Unity Console so those settings remain available.
