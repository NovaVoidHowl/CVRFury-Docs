---
layout: page
permalink: /conversion-tools/component-mass-converter
parent: Conversion Tools
title: Component Mass Converter
nav_order: 4
---

The Component Mass Converter in CVRFury 0.259.1-alpha scans a GameObject and its children for supported VRC components.

## Convert components in a hierarchy

1. Open `NVH → CVRFury → Mass Actions → Component Mass Converter` and set `Root Object`. `Use Selection` picks the
   currently selected GameObject. You can also right-click a GameObject in the Hierarchy and choose
   `CVRFury → Component Mass Converter` to open the window and scan that object.
2. Click `Scan` to refresh the results after changing the hierarchy. Select the rows you want to convert.
   You can also use `Select All` or `Select None`.
3. Click `Convert Selected` and review the status on each row. Click a row's hierarchy path to find its source
   GameObject.

## Supported conversions

- VRC Contact Sender → CVR Pointer
- VRC Contact Receiver → CVR Trigger
- VRC PhysBone Collider → Dynamic Bone, MagicaCloth 1, or MagicaCloth 2 colliders
- VRC Aim, Look At, Parent, Position, Rotation, and Scale Constraints → Unity Constraints

See [VRC Component Handling](/conversion-tools/vrc-component-handler) for conversion from the Inspector.

## Choose PhysBone Collider targets

Select one or more target packages on each collider row. To set targets for several colliders at once, select their
rows, choose the packages under `Apply Collider Targets To Selected Collider Rows`, and click `Apply`.

Targets depend on which packages are installed and which shapes they support. Unavailable targets are greyed out.
Dynamic Bone is unavailable for plane colliders.

After reviewing the results, click `Remove Converted VRC Colliders` to remove the original VRC PhysBone Collider
components for all successfully converted collider rows in the current results.
