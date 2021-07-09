This is a page that will describe the various ScriptableObjects ThunderKit gives access to, specifically in relation to Survivor Creation.

## SurvivorDef 
**ThunderHenry example:** `ThunderHenry/Definitions/ThunderHenryDef` 
 
The actual definition of the survivor - determines what appears on the survivor selection menu in the lobby. Must be added to the `SerializableContentPack` along with the related `BodyPrefab` and `UnlockableDef` (ThunderHenry has code that automatically adds UnlockableDefs with Achievements to the Content Pack).
| Variable            | Description                                                                                                     |
|---------------------|-----------------------------------------------------------------------------------------------------------------|
| BodyPrefab          | The main prefab used in-game duraing a run.                                                                     |
| DisplayPrefab       | The prefab used in the main menu to display the survivor.                                                       |
| UnlockableDef       | If filled, the achievement related to the `UnlockableDef` is required in order for the survivor to appear.        |
| Tokens              | Should be added by `R2API's LanguageAPI`, Tokens include the survivor's name, description and outro flavour text. |
| PrimaryColor        | Determines the colour of the Loadout UI when the survivor is selected.                                          |
| DesiredSortPosition | The sort position of the Survivor within the list. `13` is the last vanilla survivor.                           |
| Hidden              | If true, the survivor is not visible in the list until unlocked.                                                |

## SkinDef
**ThunderHenry example:** `ThunderHenry/Definitions/Skins/skinThunderHenryDefault`

Any Skins relating to the survivor must have a corresponding `SkinDef`. Must be added to the `ModelSkinController` within the `BodyPrefab's` `mdl` GameObject. The proper setup for SkinDefs requires the **[PrefabReferencePropertyDrawer](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#prefabreferencepropertydrawer)**, which was created by Ghor (A Risk of Rain 2 Developer). Without this, it is impossible to reference GameObjects nested within a Prefab from outside of it (the definition).
| Variable                    | Description                                                                                                                                                               |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| BaseSkins                   | Used for alternate skins, `RendererInfos` not in the `SkinDef` will instead use the attributes from the `BaseSkin` instead.                                                     |
| Icon                        | The Icon of the skin, usually following [this template].                                                                                                                  |
| NameToken                   | The related Token for the skin's name, displayed to the player in the Survivor Loadout menu.                                                                              |
| UnlockableDef               | Required Unlockable for the Skin. If the related Achievement isn't unlocked, the skin will be unavailable. Leave empty for the Default skin.                                    |
| RootObject                  | Must be the `mdl` GameObject of the Body Prefab relating to the skin.                                                                                                     |
| RendererInfos               | Model Renderers that are affected by the skin and their new material. The default skin must match the `RendererInfo`s within `BodyPrefab's` `CharacterModel` `BaseRendererInfos` within the `mdl` GameObject. |
| GameObjectActivations       |                                                                                                                                                                           |
| MeshReplacements            | Any replacements to meshes are added here.                                                                                                                                |
| ProjectileGhostReplacements | For replacing the `ProjectileGhosts` connected to a `Projectile`.                                                                                                         |
| MinionSkinReplacements      | Any Minions created by the Survivor can have their SkinDefs replaced here.                                                                                                |

## SkillDef
**ThunderHenry example:** `ThunderHenry/Definitions/Skills/SlashSkillDef`

`SkillDefs` are used to define attributes of a skill on a survivor or other character. The `ActivationState` must be set to a script that inherits from `EntityState` or it's subclasses. Without the use of the 