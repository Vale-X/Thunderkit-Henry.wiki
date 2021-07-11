Descriptions of various ScriptableObjects (usually Definitions) that ThunderKit has access to. Includes Tables that describe or notes variables that are not self-explanatory. Please keep in mind that a lot of these `ScriptableObjects` have to be added to the `SerializableContentPack` of your mod in order to work correctly, but some Definitions (`UnlockableDefs` and `EntityStateTypes`) are added automatically through code within ThunderHenry.

`Note: The information below also applies to non-thunderkit mod development, but the ScriptableObjects referenced here must instead be created and stored within code instead of within Unity.`

## Contents
1. [UnlockableDef](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#unlockabledef)  
2. [SurvivorDef](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#survivordef)  
3. [SkinDef](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#skindef)  
4. [SkillDef](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#skilldef)  
5. [SkillFamily](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#skillfamily)  
6. [EntityStateConfiguration](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#entitystateconfiguration)  
7. [NetworkSoundEventDef](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#networksoundeventdef)  
8. [BuffDef](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#buffdef)  
9. [CharacterCameraParams](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#charactercameraparams)  
10. [ItemDisplayRuleSet](https://github.com/Vale-X/Thunderkit-Henry/wiki/Scriptable-Objects#itemdisplayruleset)  

## Tokens
Tokens are string variables used within ScriptableObjects and other components throughout the game. They are usually used to easily translate the game to other languages, but it's good to use these to both avoid conflicts and have a centrilised location to change them. Tokens must be added to the game through `R2API's` `LanguageAPI`. An example can be seen within `ThunderHenry/Scripts/Tokens.cs`. The tokens must be manually entered into the string token variable, so keep that in mind if you make any changes to Tokens throughout development.

## UnlockableDef
**ThunderHenry example:** `ThunderHenry/Definitions/Unlockables/Characters.ThunderHenry`

UnlockableDefs are unique in that they require a BaseAchievement and AchievementDef to be associated with them in order to work. The current setup of ThunderHenry allows the easy creation of a new Achievement by duplicating one of the Achievement scripts in `ThunderHenry/Scripts/Achievements` and editing the values accordingly, then creating an UnlockableDef to go with it. The code within ThunderHenry sorts out the rest. The BaseAchievement script contains all the conditions for unlocking the achievement, and the AchievementDef holds the information like tokens and identifiers.

| Variable  | Description                                                                                                                       |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------|
| NameToken | Must match the Name Token within the AchievementDef (For ThunderHenry, this is set within the Achievemnt script mentioned above). |
| Hidden    | Hides the unlockable's achievement from the logbook if true, until unlocked.                                                      |

## SurvivorDef 
**ThunderHenry example:** `ThunderHenry/Definitions/ThunderHenryDef` 
 
The actual definition of the survivor - determines what appears on the survivor selection menu in the lobby. Must be added to the `SerializableContentPack` along with the related `BodyPrefab` and `UnlockableDef` (ThunderHenry has code that automatically adds UnlockableDefs with Achievements to the Content Pack).
| Variable            | Description                                                                                                     |
|---------------------|-----------------------------------------------------------------------------------------------------------------|
| BodyPrefab          | The main prefab used in-game duraing a run.                                                                     |
| DisplayPrefab       | The prefab used in the main menu to display the survivor.                                                       |
| UnlockableDef       | If filled, the achievement related to the `UnlockableDef` is required in order for the survivor to appear.        |
| PrimaryColor        | Determines the colour of the Loadout UI when the survivor is selected.                                          |
| DesiredSortPosition | The sort position of the Survivor within the list. `13` is the last vanilla survivor.                           |
| Hidden              | If true, the survivor is not visible in the list until unlocked.                                                |

## SkinDef
**ThunderHenry example:** `ThunderHenry/Definitions/Skins/skinThunderHenryDefault`

Any Skins relating to the survivor must have a corresponding `SkinDef`. Must be added to the `ModelSkinController` within the `BodyPrefab's` `mdl` GameObject. The proper setup for SkinDefs requires the **[PrefabReferencePropertyDrawer](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#prefabreferencepropertydrawer)**, which was created by Ghor (A Risk of Rain 2 Developer). Without this, it is impossible to reference GameObjects nested within a Prefab from outside of it (the definition).

| Variable                    | Description                                                                                                                                                               |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| BaseSkins                   | Used for alternate skins, `RendererInfos` not in the `SkinDef` will instead use the attributes from the `BaseSkin` instead.                                                     |
| UnlockableDef               | Required Unlockable for the Skin. If the related Achievement isn't unlocked, the skin will be unavailable. Leave empty for the Default skin.                                    |
| RootObject                  | Must be the `mdl` GameObject of the Body Prefab relating to the skin.                                                                                                     |
| RendererInfos               | Model Renderers that are affected by the skin and their new material. The default skin must match the `RendererInfo`s within `BodyPrefab's` `CharacterModel` `BaseRendererInfos` within the `mdl` GameObject. |
| GameObjectActivations       | GameObjects within the BodyPrefab listed here will be set to active at runtime.                                                                                                                                                                           |
| MeshReplacements            | Any replacements to meshes are added here.                                                                                                                                |
| ProjectileGhostReplacements | For replacing the `ProjectileGhosts` connected to a `Projectile`.                                                                                                         |
| MinionSkinReplacements      | Any Minions created by the Survivor can have their SkinDefs replaced here.                                                                                                |

## SkillDef
**ThunderHenry example:** `ThunderHenry/Definitions/Skills/SlashSkillDef`

`SkillDefs` are used to define attributes of a skill on a survivor or other character. The `ActivationState` must be set to a script that inherits from `EntityState` or it's subclasses. Without the use of the **[SerializableEntityState Editor script](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#serializableentitystate-editor-script)**, the ActivationState requires a very specific string in order to work.

| Variable               | Description                                                                                                                                                                                                                                               |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SkillName              | Plaintext Skill Name. Has no direct effect in-game, and is just used for easy Identification in the Inspector.                                                                                                                                            |
| KeywordTokens          | Attaches Keywords to the skill, which is shown when you hover over the skill in survivor select. Custom keywords can be added with the `LanguageAPI`, just like any other keyword. Only used for visual purposes, and does not have any gameplay effects. |
| ActivationStateMachine | The name of the `EntityStateMachine` within the `BodyPrefab` that the skill will be used on. Must match an existing `EntityStateMachine`, otherwise will fail.                                                                                            |
| ActivationState        | The relevant `EntityState` script that will be used on skill activation.                                                                                                                                                                                  |
| InterruptPriority      | The priority of this skill. Overrides a currently activated skill in the same `EntityStateMachine` if the InterruptPriority of the current skill is the same or lower.                                                                                    |
| IsCombatSkill          | Determines if the skill activates combat related timers. Cancels Out-Of-Combat items and effects if activated while true.                                                                                                                                 |
| MustKeyPress           | If true, each activation of the skill requires a new key press. If false, the skill will continuously activate while the key is held down (if available).                                                                                                 |

## SkillFamily
**ThunderHenry example:** `ThunderHenry/Definitions/Skills/Families/ThunderHenrySecondaryFamily`

`SkillFamilies` contain the `SkillDefs` for a slot (Primary, Secondary, etc) and are used within the `GenericSkill` components in a `BodyPrefab`. This is also where UnlockableDefs are attached to skills, making them require an achievement if set-up correctly.

| Variable            | Description                                                   |
|---------------------|---------------------------------------------------------------|
| Variants            | Contains the relevant `SkillDef`. Add an `UnlockableDef` in order to lock the skill behind an Achievement. |
| DefaultVariantIndex | The default skill that is selected/used within the Family.    |

## EntityStateConfiguration
**ThunderHenry example:** `ThunderHenry/Definitions/Skills/StateConfigs/ThunderHenry.SkillStates.SlashCombo`

`EntityStateConfigurations` are how you set variables for Assets within `EntityStates`. Within the original HenryTutorial, you would set the assets by getting a reference to them within `Assets.cs`. `EntityStateConfigurations` are an alternative method that's used by Hopoo and vanilla Risk of Rain 2, but require a specific setup considering we are making a mod - because of that, there's some additional explanation needed.

In order to set up and use an `EntityStateConfiguration`, two things are required. The AssemblyQualifiedName (explained in the table below), and the variables within the `EntityState` you are creating a configuration for. The variables you set with `EntityStateConfigurations` must specifically be `public` and have `[SerializeField]` attached to them - without this, there are likely to be issues with the config.

| Variable                   | Description                                                                                                                                                                                                                                                                                                                                             |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TargetType                 | The `AssemblyQualifiedName` is different per dll mod. Make sure `Debug` is enabled within `ThunderHenryPlugin`, then build and run the mod. Within the Debug Log, you will see a print out along the lines of `DEBUG: TypeName print:`. This is what you must have within AssemblyQualifiedName, replacing the state to the desired EntityState for each configuration. |
| SerialisedFieldsCollection | Each entry is for setting a singular variable: make sure the `FieldName` matches the name of the variable, and you put the appropriate type in either the `StringValue` or `ObjectValue`.                                                                                                                                                               |

## NetworkSoundEventDef
**ThunderHenry example:** `ThunderHenry/Definitions/NetworkSounds/nseThunderHenrySwordHit`

**`Note: Sound setup requires the use of WWise, which has not been setup for ThunderHenry currently. WWise must be installed into unity within a fresh project.`**

`NetworkSoundEventDefs` are simple ScriptableObjects that have the name of a sound effect within, usually used for EntityStates.

| Variable  | Description                                                   |
|-----------|---------------------------------------------------------------|
| EventName | The string name of the sound for this `NetworkSoundEventDef`. |

## BuffDef
**ThunderHenry example:** `ThunderHenry/Definitions/Buffs/ThunderHenryArmorBuff`

`BuffDefs` do not contain the buffs themselves, but rather are simply 'tags' that can be granted or removed from bodies - it then becomes easy to detect if a body has this 'tag', and apply the intended effect to said body. ThunderHenry's buff effect can be found within the `Hooks` section of `ThunderHenryPlugin`.

| Variable   | Description                                                                                               |
|------------|-----------------------------------------------------------------------------------------------------------|
| BuffColour | If using an icon with white colouration only, you can customise the colour of the `IconSprite` with this. |
| EliteDef   | Associated Elite Def, if any.    |
| IsDebuff   | If enabled, this buff counts towards negative effects for items like Death Mark.                          |
| StartSfx   | Sound effect that's triggered when the buff is applied.                                                   |

## CharacterCameraParams
**ThunderHenry example:** `ThunderHenry/Definitions/ccpThunderHenry`

`CharacterCameraParams` are the settings for the survivor's camera.

| Variable               | Description                                                          |
|------------------------|----------------------------------------------------------------------|
| Pitch                  | Set the minimum and maximum of how much you can look up/down.        |
| WallCushion            | The distance between the camera and the wall when collision happens. |
| PivotVerticalOffset    | Offsets the pivot for the camera.                                    |
| StandardLocalCameraPos | Locally changes the position of the camera.                          |

## ItemDisplayRuleSet
**ThunderHenry example:** `ThunderHenry/Definitions/idrsThunderHenry`

The intended use it to manually fill in the item display settings. However, since the ThunderHenry project doesn't have access to the item prefabs directly, we must instead use a slightly adapted version of the method from the original Henry. Plug in the `ItemDisplayRuleSet` (which is not in the RoR2 section of the create menu) to the Body `mdl's` `CharacterModel` component. Then, within `ItemDisplays.cs`, you can set the item display settings of each SurvivorDef through a method - using the **[ItemDisplayPlacementHelper](https://thunderstore.io/package/KingEnderBrine/ItemDisplayPlacementHelper/)**.

| Variable                 | Description                                                                                    |
|--------------------------|------------------------------------------------------------------------------------------------|
| NamedItemRuleGroups      | Uses an Item name as reference for setting the item display.                                   |
| NamedEquipmentRuleGroups | Uses an Equipment name as reference for setting the item display.                              |
| KeyAssetRuleGroups       | Uses a direct object as reference for setting the item display. This is used for ThunderHenry. |