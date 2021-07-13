# Introduction
**This tutorial expects you to have read [ThunderKit: First Steps](https://github.com/risk-of-thunder/R2Wiki/wiki/Thunderkit:-First-Steps) and [Creating Mods with Thunderkit](https://github.com/risk-of-thunder/R2Wiki/wiki/Creating-Mods-with-Thunderkit). It also expects have a basic understanding of Unity related concepts, such as Components and Prefabs. Previous experience in Risk of Rain 2 Modding is advised (I recommend that you check out the [original HenryTutorial](https://github.com/ArcPh1r3/HenryTutorial)) as well.**

This is a rough guide for the creation of Survivors within Risk of Rain 2, using ThunderKit and the ThunderHenry project. It also helps introduce the ThunderKit workflow - as there are a lot of changes in how you create compared to creating mods without ThunderKit. To get started, please download the **[ThunderHenry project](https://github.com/Vale-X/Thunderkit-Henry)** by clicking the green `Code` button and selecting `Download Zip`. Extract the folder within the downloaded Zip file to an appropriate location, and open the `ThunderKitHenry` folder within as a Unity Project.

The ThunderHenry Unity project is a ThunderKit project with Rain Of Stages installed, along with some additional tools and packages added to make development a bit easier. This includes:

* [R2API](https://thunderstore.io/package/tristanmcpherson/R2API/)
* [StubbedShaderConverter](https://github.com/Vale-X/StubbedShaderConverter)
* KingEnderBrine's [SerializableEntityState Editor script](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#serializableentitystate-editor-script)
* ~~Ghor (RoR2 Developer)'s [PrefabReferencePropertyDrawer](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#prefabreferencepropertydrawer)~~ Not publicly available until released with a License from Hopoo.
* PassivePicasso (Twiner)'s [UnlockableDef Creator](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#unlockabledef-creator)

The main bulk of the content is within the `Survivors` folder. Inside is `ThunderHenry` folder which contains the ThunderHenry survivor assembly definition and related content. If you duplicate this folder, the newly created folder's content will reference the previous folder. Please keep this in mind, and perhaps use two seperate instances of the ThunderHenry project - one for reference, and one for your custom survivor development.

# ThunderKit Workflow
Creation of survivors differ massively between the original Henry and ThunderKit Henry creation. This is due to the fact that you have access to all of the components and scripts that are within Risk of Rain 2. You can create an entire survivor without using an existing one as a base (which is what original Henry does), which means you must match the game's requirements for a survivor in order for things to function correctly. 

[IMAGE HERE]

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

There is a unique aspect to creating Skills using Thunderkit beyond the use of `SkillDefs` and `SkillFamilies` (See **[[Scriptable Objects List | Scriptable-Objects]]** for an explanation on these `ScriptableObjects`. This is due to the use of **[[EntityStateConfigurations| Scriptable-Objects#entitystateconfiguration]]** to set references within an EntityState.

## Layers/Tags

Layers and Tags must also be kept in mind when creating ThunderKit survivors, as a GameObject with an incorrect Layer or Tag can cause issues within the game. You can set a GameObject's Layer/Tag above the transform settings of the GameObject in unity, shown in the picture below. Underneat is a list of Layers and Tags and their description.

[IMAGE HERE]

| Tag            | Description |   | Layer                            | Description |
|----------------|-------------|---|----------------------------------|-------------|
| Untagged       |Test Test Test Test Test Test Test Test Test Test Test Test Test             |   | 0: Default                       | Test Test Test Test Test Test Test Test Test Test              |
| Respawn        |             |   | 1: TransparentFX                 |             |
| Finish         |             |   | 2: IgnoreRaycast                 |             |
| EditorOnly     |             |   | 4: Water                         |             |
| MainCamera     |             |   | 5: UI                            |             |
| Player         |             |   | 8: FakeActor                     |             |
| GameController |             |   | 9: NoCollision                   |             |
| Colored        |             |   | 10: Pickups                      |             |
| BulletCollide  |             |   | 11: World                        |             |
| InitialBurst   |             |   | 12: EntityPrecise                |             |
| Chest          |             |   | 13: Debris                       |             |
| CamAttachPoint |             |   | 14: Projectile                   |             |
|                |             |   | 15: CollideWith CharacterHullOnly |             |
|                |             |   | 16: ManualRender                 |             |
|                |             |   | 17: Ragdoll                      |             |
|                |             |   | 18: NoDraw                       |             |
|                |             |   | 19: PrefabBrush                  |             |
|                |             |   | 20: PostProcess                  |             |
|                |             |   | 21: UI, WorldSpace               |             |
|                |             |   | 22: PlayerBody                   |             |
|                |             |   | 23: EnemyBody                    |             |
|                |             |   | 24: TriggerZone                  |             |