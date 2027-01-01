---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: page
permalink: /install
title: Install
nav_order: 3
---

## Install Prerequisites

### Unity

Please download and install from the official unity site\
[Manual Downloads Page Link](https://unity.com/releases/editor/whats-new/2022.3.58f1#installs)\
[Unity Hub Link](unityhub://2022.3.58f1/ed7f6eacb62e)

### Git

Git is needed to install the project package via the unity package manager, please download from the official
[Git site](https://git-scm.com/)

### ChilloutVR CCK

This package is for use with the ChilloutVR CCK, please download from the official ChilloutVR Interactive
[downloads page](https://docs.chilloutvr.net/cck/setup/)

______________________________________________________________________

## Unity Package Prerequisites

Note the following should be auto installed to the project by adding this package

- com.unity.nuget.newtonsoft-json: 3.1.0
- com.unity.vectorgraphics: 2.0.0-preview.21
- com.unity.editorcoroutines: 1.0.0

## Installation

1. In unity open the `Package Manager` window
2. Click the plus button in the top left of that window and choose the `Add packages from git URL` option
3. Paste in the git url of this repo `https://github.com/NovaVoidHowl/CVRFury.git#alpha`
4. Click the add button

The script should then be ready to configure via `NVH -> CVRFury -> Tool Setup`.

Open the `App Components` tab in Tool Setup and install the required components.

### Upgrading an existing project

After updating to CVRFury 0.259.1-alpha, update `CVRFuryModuleInstaller_Core.cs` to version 0.60.0 or later in
`NVH → CVRFury → Tool Setup → App Components`. If you previously installed the MagicaCloth 2 helper, see
[Legacy MagicaCloth 2 scripts](/common-issues#legacy-magicacloth-2-scripts).

### Optional physics packages

Install Dynamic Bone, MagicaCloth 1, or MagicaCloth 2 in Unity to use that package's colliders. CVRFury detects the
installed packages automatically for [Avatar Body Colliders](/components/avatar-body-colliders) and
[VRC component conversion](/conversion-tools/vrc-component-handler).

## Core Update Manager

Should you want to switch to a different release channel or specific release of the software, you can do this via the menu
option at `NVH -> CVRFury -> Update Manager`

{: .info-no-title }

> <img src="assets/images/icons/info.512x512.png" alt="warning" width="25" height="25"> \
> Note it is recommended to restart unity after switching to a new channel or specific release
