### This tutorial is WORK IN PROGRESS, it has not been fully updated for SOTV.

# Introduction
**This tutorial expects you to have read [ThunderKit: First Steps](https://github.com/risk-of-thunder/R2Wiki/wiki/Thunderkit:-First-Steps) and [Creating Mods with Thunderkit](https://github.com/risk-of-thunder/R2Wiki/wiki/Creating-Mods-with-Thunderkit). It also expects have a basic understanding of Unity related concepts, such as Components and Prefabs. Previous experience in Risk of Rain 2 Modding is advised (I recommend that you check out the [original HenryTutorial](https://github.com/ArcPh1r3/HenryTutorial)) as well. Each section within this tutorial has any relevant links under the subheader.**

This is a rough guide for the creation of Survivors within Risk of Rain 2, using ThunderKit and the ThunderHenry project. It also helps introduce the ThunderKit workflow - as there are a lot of changes in how you create compared to creating mods without ThunderKit. To get started, please download the **[ThunderHenry project](https://github.com/Vale-X/Thunderkit-Henry)** by clicking the green `Code` button and selecting `Download Zip`. Extract the folder within the downloaded Zip file to an appropriate location, and open the `ThunderKitHenry` folder within as a Unity Project.

![ThunderHenry Project Unity](https://i.imgur.com/KC3AdOG.png)

The ThunderHenry Unity project is a ThunderKit project with Rain Of Stages installed, along with some additional tools and packages added to make development a bit easier. This includes:

* [R2API](https://thunderstore.io/package/tristanmcpherson/R2API/)
* [StubbedShaderConverter](https://github.com/Vale-X/StubbedShaderConverter)
* KingEnderBrine's [[SerializableEntityState Editor script|Troubleshooting-and-Miscellaneous#serializableentitystate-editor-script]]
* ~~Ghor (RoR2 Developer)'s [[PrefabReferencePropertyDrawer|Troubleshooting-and-Miscellaneous#prefabreferencepropertydrawer]]~~ Not publicly available until released with a License from Hopoo.
* PassivePicasso (Twiner)'s [[UnlockableDef Creator|Troubleshooting-and-Miscellaneous#unlockabledef-creator]]

The main bulk of the content is within the `Survivors` folder. Inside is `ThunderHenry` folder which contains the ThunderHenry survivor assembly definition and related content. If you duplicate this folder, the newly created folder's content will reference the previous folder. Please keep this in mind, and perhaps use two seperate instances of the ThunderHenry project - one for reference, and one for your custom survivor development.

# ThunderKit Workflow
Creation of survivors differ massively between the original Henry and ThunderKit Henry creation. This is due to the fact that you have access to all of the components and scripts that are within Risk of Rain 2. You can create an entire survivor without using an existing one as a base (which is what original Henry does), which means you must match the game's requirements for a survivor in order for things to function correctly. 

[IMAGE HERE]

## Setting Up ThunderHenry

ThunderHenry, like all ThunderKit based projects, requires a reference to the Risk of Rain 2's assemblies in order to function. Upon loading hte project, you should receive a popup for the ThunderKit settings window, which will prompt you to click on `Locate Game`. Select your Risk of Rain 2.exe file from wherever your game is installed, and it should import everything necessary for RoR2 modding.

Afterwards, the ThunderHenry Assembly Definition within `Assets\Survivors/ThunderHenry/ThunderHenry.asmdef` will require a reference to the `Assembly-CSharp.Public.dll` Assembly. This assembly can be found in the `Assets\Assemblies` folder If it isn't appearing in the `.asmdef` list, make sure the `Exclude Platforms: Editor` is unchecked when selecting `Assembly-CSharp.Public.dll`.

## Renaming ThunderHenry

Due to how Unity References work, it's not possible to simply copy the folder, as such, the `Survivors/ThunderHenry` folder and contents within should be renamed for your own survivor (It is reccomended to have two copies of the ThunderHenry project, one for reference, and one for your survivor) Below are the things that should be kept in mind when renaming the project to seperate it from ThunderHenry.

1. `Survivors/ThunderHenry` folder
2. Contents within `Survivors/ThunderHenry/`. ContentPack, Manifest and contents, assembly definion and contents, and all variables inside said assets.
3. `ThunderHenry` or `Henry` words within scripts. Reccomended to not use `Replace`, instead go through each script and `Right click > Rename` things seperately.
4. `Survivors/ThunderHenry/Scripts/Assets.cs` - match name of assetBundleName to Manifest's new AssetBundleName and contentPackName to `ThunderHenryContentPack's` new name.
5. Tokens within `Survivors/ThunderHenry/Scripts/Tokens.cs`.
6. Definitions and other prefabs.

## Building ThunderHenry
ThunderHenry comes with the default `Stage` pipeline from ThunderKit in the folder (`Survivors/ThunderHenry/Stage.asset`). Hitting Execute will build the mod in the unity project foder: `ThunderkitHenry/ThunderKit/Staging/ThunderHenry/plugins/ThunderHenry`. The `AssetBundle` is built seperately from the mod, and must stay with the `.dll` file. These are the minimum required files for the mod to work correctly.

When building for a release, select the `Stage` pipline and within `Stage Asset Bundles`, select `Chunk Based Compression` within `Asset Bundle Build Options`. This takes longer to build, but results in a much smaller file! Otherwise, use `Uncompressed Asset Bundle` for faster build times.

![ThunderKit Release Build Compression](https://i.imgur.com/GXgx7xi.png)

## Creating a new mdl prefab

When using ThunderHenry as a template, it's reccomended to use a basic `mdl` prefab to create the base for both the `Body` and `Display` prefabs. This seperate `mdl` prefab can contain shared components used in both the `Body` and `Display` prefabs making it easier to update both. **Please note, that the `mdl` prefab within the `Body` and `Display` prefabs *MUST* be unpacked, otherwise there will be issues with SkinDef creation**.

The following components can be shared and set up within the `mdl` prefab:

1. `Animator`
2. `CharacterModel`
3. `DynamicBone` and `DynamicBoneColliders`.
5. Any `Colliders` on the character.
6. Any `RigidBody` components`.
7. Any `CharacterJoint` components (for Ragdoll connections).

## Body Prefabs/Components
**[[Player Body Components List| Components#player-body-components]]**  

`ThunderHenryBody` within `HenryAssets` is an entire Survivor Body prefab, created from scratch. Within is all of the components and assets that make a BodyPrefab work as a survivor, so deleting necessary ones will likely cause bugs and issues. See **[[Body Components for a descriptive list | Components#player-body-components]]** of what each component within ThunderHenryBody does. Other prefabs, such as for projectiles, visual effects, and others, also need to be given the correct components in order to function.

**Important Note: While working with RoR2 Components, you may see much more variables within than expected. Most of these are private variables that are set by the component itself, and do not need to be set within Unity.**

## Scriptable Objects
**[[Scriptable Objects List | Scriptable-Objects]]**  

Along with full prefabs, a feature that was not available previously is the use of `ScriptableObjects`. These are creatable assets that contain code and variables. `ScriptableObjects`  (Such as SkillDefs) were previously created within c# code, but through the use of Thunderkit, you can instead create them directly within Unity. An example of this would be `ThunderHenryDef` within `ThunderHenry/Definitions'; simply including this within the `SerializableContentPack` will add the survivor to the lobby survivor menu.

The various `ScriptableObjects` you have access to are in the `Assets/Create` menu, with most being in the `RoR2` category. You can find more information about RoR2's **[[Scriptable Objects and Definitions here | Scriptable-Objects]]**.

## Projectiles/VFX
**[[Projectile Components List| Components#projectile-components]]**  
**[[Ghost Projectile Components List| Components#ghost-components]]**  

Much like Body Prefabs, the components usually added or set up through code within the original Henry must be directly added to the prefabs within Unity. The visuals for a projectile (the Ghost) are usually seperate from the main projectile prefab, due to the fact that said ghost may be swapped out within `SkinDefs`. Some Projectiles (such as the Beetle Queen's Acid attack) have the visual effects within the Projectile instead of the ProjectileGhost. 

`ThunderHenry/HenryAssets/Prefabs/Projectiles` contains an example projectile, the `HenryBombProjectile`. It contains the components necessary for the bomb, but there are many different components you can add to a projectile. See the **[[Projectile Components List| Components#projectile-components]]** for available projectile related components and **[[Ghost Projectile Components | Components#ghost-components]]** for visual effect ghost related components.  

## Skills/EntityStates
**[[Skill Defs|Scriptable-Objects#SkillDef]]**  
**[[Skill Family|Scriptable-Objects#SkillFamily]]**  
**[[Entity State Configuration|Scriptable-Objects#entitystateconfiguration]]**  
**[[InterruptPriority|Troubleshooting-and-Miscellaneous#interruptpriority]]**

### EntityStates
There is a unique aspect to creating Skills using Thunderkit beyond the use of `SkillDefs` and `SkillFamilies`. This is due to the use of **[[EntityStateConfigurations| Scriptable-Objects#entitystateconfiguration]]** to set references within an EntityState.

Within the original HenryTutorial, you would set the assets by getting a reference to them within `Assets.cs`. `EntityStateConfigurations` are an alternative method that's used by Hopoo and vanilla Risk of Rain 2, but require a specific setup considering we are making a mod - because of that, there's some additional explanation needed.

In order to set up and use an `EntityStateConfiguration`, two things must be set correctly. The `AssemblyQualifiedName` variable within the Configuration and the variables themselves within the `EntityState` script. The variables within a script that you set with `EntityStateConfigurations` must specifically be `public` and have `[SerializeField]` attached to them - without this, there are likely to be issues with the config.

`AssemblyQualifiedName` must not only contain the EntityState with it's namespace, but also the Assembly (`.dll` file) that the EntityState resides in. You can get a print out of what this should be through ThunderHenry. Make sure `Debug` is enabled within `ThunderHenryPlugin`, then build and run the mod. Within the Debug Log, you will see a print out along the lines of `DEBUG: TypeName print:`. This is what you must have within AssemblyQualifiedName, replacing the `EntityState` listed at the beginning to the desired `EntityState` for each configuration.

Check the image below for a quick summary of skill setup in ThunderKit (Open image in new tab for bigger text).

![ThunderHenry Risk of Rain 2 Tutorial Skills SkillStates SkillDef EntityStateConfiguration AssemblyQualifiedName](https://i.imgur.com/KwAKDFR.png)

### Adding additional skill families
Extra skill families are rather simple to add - you simply need to add a new `GenericSkill` component onto the Body Prefab, and add the `SkillFamily` to it. The Skill Name determines the name that appears on the left within loadout selection. However, keep note this does not add extra skill slots or buttons - that requires more custom modding or the use of another mod in tandem.

### Passives

Passives are unique in that, instead of being contained within a skill, they are effectively just extra tokens and an icon in the character select screen. To add a passive, go to the `SkillLocator` component in your surivor's `CharacterBody`, expand the `Passive Skill` section. You can then enable passives on the survivor, and attach appropriate tokens and icons. You need to add the code for your passive anywhere you think is appropriate. For example, ThunderHenry's passive is in his custom `HenryController` component on his `CharacterBody`.

![ThunderHenry's passive skill](https://i.imgur.com/1CXwJoz.png)

## Tags and Layers
**[[Tags|Troubleshooting-and-Miscellaneous#tags]]**  
**[[Layers|Troubleshooting-and-Miscellaneous#layers]]**  

Layers and Tags must also be kept in mind when creating ThunderKit survivors, as a GameObject with an incorrect Layer or Tag can cause issues within the game. You can set a GameObject's Layer/Tag above the transform settings of the GameObject in unity, shown in the picture below. See **[[Tags and Layers|Troubleshooting-and-Miscellaneous#tags-and-layers]]** for information on each type.

![ThunderKit Layers and Tags](https://i.imgur.com/YAY5g5Y.png)

## Sounds
**The creation of Sounds requires a `WWise` Unity installation, which as of now has not been added to the ThunderHenry unity project. A future release will fully support custom sound creation along with a tutorial on how to do so. WWise must be installed on a fresh unity project in order to work correctly.**

## Troubleshooting

There are many miscellaneous issues and little things that can happen while working in ThunderKit. The [[Troubleshooting and Miscellaneous|Troubleshooting-and-Miscellaneous#troubleshooting]] page contains thunderkit related things and solutions.


# WIP
Content within this section is stored to be used later, and not currently reccomended to follow.

<details>
  <summary>Renaming ThunderHenry New</summary>
## Renaming ThunderHenry [Thunder_Henry_Converter]

Thanks to the work of `A Festive book852#3902`, a tool called [Thunder_Henry_Converter](https://github.com/56kyle/thunder_henry_converter) has been created for ThunderHenry that duplicates the `Survivors/ThunderHenry` folder and renames everything that mentions 'ThunderHenry' to a desired name. This makes renaming ThunderHenry a much easier and less tedious endeavour than before.

1. Download `Thunder_Henry_Converter` from the github.
2. If using a freshly downloaded copy of ThunderHenry, load up the project in unity to allow all the assets to process, then `Locate Game` within the ThunderKit settings window to fully setup the project.
3. Export the contents of the `Thunder_Henry_Converter` zip file to a folder, then open said folder. Within the address bar of file explorer, type `cmd` and press enter to open the command prompt in the correct location.
4. Enter `pip install -r requirements.txt` to install prerequisites for the tool.
5. Once complete, enter `.\src\create_survivor.py <path> <survivor_name>`, where `<path>` is the directory to the `ThunderkitHenry` unity project folder (which contains `Assets` and `Packages` folders) and `<survivor_name>` is the desired name of your survivor in `snake_case`.
6. Wait until the process completes (DO NOT CLOSE THE CMD WINDOW), then open unity and wait for the files to import. After unity has finished processing, close unity. Then go back to the cmd window and press enter.
7. Repeat step 6, opening and closing unity, then pressing enter in the cmd window.
8. Wait until the script finishes.
9. Done! Upon opening the project, you should find a new folder within `Assets/Survivors` with everything renamed to your <survivor_name> input.

</details>