---
layout: page
permalink: /components/avatar-body-colliders
parent: Components
title: Avatar Body Colliders
nav_order: 3
---

The Avatar Collider Info Unit sets up body colliders for areas such as the head, hands, and feet. CVRFury 0.259.1-alpha
generates them for installed Dynamic Bone, MagicaCloth 1, and MagicaCloth 2 packages. For existing projects, update the
Module Installer Core as described in [Install](/install#upgrading-an-existing-project).

## Set up body colliders

1. Select the GameObject with your `CVR Avatar` component. In `Add Component`, choose
   `CVRFury → System → Avatar Collider Info Unit`. Unity adds `Avatar Configuration` if needed.
2. In `Avatar Configuration`, enable each type you want CVRFury to generate for this avatar. `Magica 1 Colliders`,
   `Magica 2 Colliders`, and `Dynamic Bone Colliders` are off by default.
3. In the `Avatar Collider Info Unit`, expand a body part and set its `State` to `Automatic` or `Custom`.
   Assign a `Transform` on the avatar. For mapped bones, `Auto-Assign Transform` can use a humanoid Animator.
4. Set a positive `Radius` and a `Height`. A height greater than twice the radius makes a capsule. A height at
   or below twice the radius makes a sphere. Use `Custom` to edit `Position` and `Rotation (Euler Angles)`. Click
   `Show Colliders` to preview the shapes in the Scene view.

## Choose collider types per body part

The `Collider Types` options for each active body part allow all types by default. Clear a type to skip it for that body
part. `Disabled in Avatar Configuration` means the avatar-wide switch for that type is off. `Package unavailable` in
`Avatar Configuration` means the corresponding physics package is missing and that collider type will be skipped.

With `Mirror from paired collider` enabled on one side, change the type choices on the source side and they apply to
both sides. Assign each side's `Transform` separately.

`Save Config` and `Load Config` let you reuse the settings, including collider type choices, as a JSON file. Check the
transform assignments after loading the file onto a different avatar.

## Preview the generated GameObjects

Enter Play Mode or build the avatar with the CCK. CVRFury creates one child GameObject for each enabled, available
collider type under the assigned transform. CCK builds add the colliders to the build copy. This also works on
avatars with no Data Storage Units (DSUs).
