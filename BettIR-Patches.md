# BettIR Patches
This addon adds a functionality that introduces infrared patches by converting their material to an emissive one when nightvision is enabled, utilizing BettIR NVG utility functions that change the material depending on the material state. Additionally, this addon adds a new patch framework that spawns patches as objects and attaches them to the user's equipment with `attachTo` due to the fact that vests, backpacks and headgear cannot be referenced with scripts for texture/material updates.

## How to make `CfgUnitInsignia` an IR Patch?
Simply by adding a `materialIR` entry to the config of the patch.

```cpp
class CfgUnitInsignia
{
    class BettIR
    {
        displayName = "BettIR";
        author = "Vestarr";
        texture = "BettIR_Patches\data\textures\bettir_ca.paa";
        material = "BettIR_Patches\data\materials\example-normal.rvmat";
        materialIR = "BettIR_Patches\data\materials\example-ir.rvmat"; // this parameter converts a standard patch into an IR patch (replaces the material with emissive)
    };
};
```
IR patches utilize the new `SuperExt` shader, which allows emissive maps. Click [here](https://github.com/thevestarr/bettir-nvg/blob/main/Addons/BettIR_Patches/data/materials/example-ir.rvmat) to see how the material is configured.

## How to add non-`CfgUnitInsignia` patches to my gear?
Additional patches are divided in two categories: `SelectionPatches` and `AttachedPatches`

### SelectionPatches
**Only supported by uniforms** because it's the only equipment element that can be accessed with scripting. This could be a selection in your uniform which contains an additional flag, or an IR marker - something that should glow under nightvision.
```cpp

class BettIR_Patches {
    class compatibleUniforms {
        // example listed to show off difference between SelectionPatches and AttachedPatches

        class Some_Uniform_Class {
            class SelectionPatches {
                class LeftShoulderMarker {
                    selectionIndex = 0; // index in the model's hiddenSelections[]
                    material = "BettIR_Patches\data\materials\example-normal.rvmat";      // material outside NV; empty = model's hiddenSelectionsMaterials
                    materialIR = "BettIR_Patches\data\materials\example-ir.rvmat";    // required, otherwise the entry is ignored
                };
            };
    };
};
```

### Attached Patches
Attached Patches are supported by uniforms, headgear, vests and backpacks. Because we can't simply update the textures of gear other than the uniform, they are spawned local objects (but synchronized over the network) and attached to the player's model.
```cpp
class BettIR_Patches {
    class compatibleVests {
        class V_PlateCarrierL_CTRG { // classname of the vest
            class AttachedPatches {
                class Chest { // slot name, can be anything, but it needs to be referenced later in scripts
                    patchObject = "BettIR_Generic_PatchObject"; // CfgVehicles class that will be used to render the patch
                    scale=0.1; // scale of patchObject
                    memPoint="spine3"; // which memory point of the player model to attach to
                    offset[] = {0.02,0.185,0.029}; // offset from the mempoint
                    angles[] = {182.0,-12.0,0.0}; // yaw, pitch, roll in degrees
                };
            };
        };
    };
};
```

#### How do I know what values I should use in my AttachedPatches config?
Rest easy. Just set it all to some default values, e.g.:
```cpp
scale=1.0;
offset[] = {0.0,0.0,0.0};
angles[] = {0.0,0.0,0.0};
```
Build your addon and open the game, jump in the editor/arsenal, and in the console run:
```sqf
[_category, _gearClass, _slot, _previewPatch] call BettIR_Patches_fnc_openSlotTuner;
```
where:
* `_category` [STRING] - category of your gear (`vest`/`backpack`/`headgear`/`uniform`)
* `_gearClass` [STRING] - class name of your gear, e.g. `V_PlateCarrierL_CTRG` in the above example
* `_slot` [STRING] - name of the slot in the config, e.g. `Chest` in the above example
* `_previewPatch` [STRING] (optional) - `CfgUnitInsignia` entry for preview, defaults to "BettIR"

In the case of the above example we'd run
```sqf
["vest", "V_PlateCarrierL_CTRG", "Chest", "BettIR"] call BettIR_Patches_fnc_openSlotTuner;
```
the slot tuner is a tool which should guide you through aligning your patch with the model, and exporting the updated config to your clipboard.

#### How do I apply an attached patch?
This mod does not currently have any UI for attaching patches. You can do it via scripting by calling the `BettIR_Patches_fnc_setPatch` function. It's built this way to give mission creators more freedom in applying patches to loadouts:
```sqf
[_unit, _category, _slot, _patch] call BettIR_Patches_fnc_setPatch;
```
where:
* `_unit` [OBJECT] - the unit which should receive the patch, e.g. `player`
* `_category` [STRING] - category of your gear (`vest`/`backpack`/`headgear`/`uniform`)
* `_slot` [STRING] - name of the slot in the config, e.g. `Chest` in the above example
* `_patch` [STRING] - `CfgUnitInsignia` entry, empty string clears the slot

You can also remove a patch the same way with `BettIR_Patches_fnc_clearPatch` (except there is no `_patch` argument).