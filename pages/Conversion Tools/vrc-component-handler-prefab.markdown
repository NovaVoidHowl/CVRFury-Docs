---
layout: page
permalink: /conversion-tools/vrc-component-handler
parent: Conversion Tools
title: VRC Component Handling
nav_order: 2
---

## VRC Component Handling

CVRFury includes native stubs for all VRC and VRCFury components, meaning VRC components such as PhysBones,
PhysBoneColliders, Contacts, and VRC Constraints can exist in your scene without causing script errors.

You can convert supported components individually from their inspectors or together with the
[Component Mass Converter](/conversion-tools/component-mass-converter).

### Validator

The CVRFury Validator window will scan the GameObject set in the `Root Object` field (and all its children)
and flag any VRC components that need to be converted or removed before build/upload.

There are two ways to open the Validator:

- Via the menu bar: `NVH → CVRFury → Validator`
- Right-click any GameObject in the hierarchy and choose `CVRFury → Validate Components` — this will open
  the Validator with that object already set as the Root Object

Once open, you can also click `Use Selected` to set the Root Object from whatever is currently selected in
the hierarchy, then click `Refresh` to run the scan.

Clicking on any entry in the results list will select that GameObject in the hierarchy, making it easy to
jump straight to the component that needs attention.

<div align="left">
  <img
    src="/assets/images/conversion-tools/validator-vrc-warnings.png"
    alt="CVRFury Validator window showing VRC component warnings"
  >
</div>

### Per-Component Conversion

Use the conversion controls on a supported VRC component in the Inspector to convert it.

<div align="left">
  <img
    src="/assets/images/conversion-tools/component-conversion-button.png"
    alt="Example of a VRC component with its per-component conversion button in the inspector"
  >
</div>

The available conversions are listed below.

- VRC Contact Sender → CVR Pointer
- VRC Contact Receiver → CVR Trigger
- VRC Constraints → Unity Constraints
- VRC PhysBone Collider → Dynamic Bone, MagicaCloth 1, or MagicaCloth 2 colliders

PhysBone Collider targets depend on the installed physics packages. VRC PhysBone components have a remove option and
need to be set up separately in your chosen physics system.

{: .info-no-title }

> <img src="../assets/images/icons/info.512x512.png" alt="info" width="25" height="25"> \
> You do not need to manually remove PhysBone or PhysBone Collider components — the build/upload process
> automatically strips VRC components before the avatar is uploaded.

{: .warning-no-title }

> Notes:
>
> - PhysBone stubs allow you to inspect the values saved in the component but do not
>   implement any physics for your avatar.
> - VRC Contacts conversions only apply to components, not animations. This should not be an issue as VRC does not
>   permit animating the values of a contact at runtime ref [3rdparty extended docs](https://vrc.school/docs/Avatars/Contacts/#204b815eb3ba49c7af6c32aef243e484)
> - Variables triggered by CVR Triggers must currently be set as global (this can be done via the
>   `Component Dev Mode Enabler` component)
>
> <div align="left">
>   <img
>     src="/assets/images/conversion-tools/Triggers-Global-Only.png"
>     alt="CVR Trigger component showing the global parameter requirement"
>   >
> </div>
