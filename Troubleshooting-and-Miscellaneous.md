# Troubleshooting

### My RoR2 scripts are missing!
You can fix this issue by going into the `Packages/Risk of Rain 2` and right clicking on `Assembly-CSharp` and hitting `Reimport`. Do not use `Reimport All`, as that takes far too long.

### My mod build isn't updating!
If you've only updated the code of a mod, make sure you refresh the `Scripts` folder to update unity with the newest versions of the scripts.

### My survivor is moving around weirdly/flying!
This is likely due to how you've set up `Collisions` and the `RigidBody` within the survivor's prefab. It is caused by your survivor colliding with itself. Make sure all of the Tags and Layers are correctly set, and that all of the colliders used within your `Armature` have `IsKinematic` set to `true`.

### Enemies aren't attacking my survivor!
This is likely due to your `MainHurtbox` not being setup correctly. Make sure you have the `MainHurtbox GameObject` within your survivor's body prefab, the `HurtBox` component is setup correctly, and said component is referenced within the mdl's `HurtBoxGroup` component.

# InterruptPriority

When skills are acting strange, one of the first things to look at is `InterruptPriority`. This is generally located within two places: the `SkillDef` and the `.cs` code of the skill state itself. InterruptPriority allows one skill to end the activation of another skill early, and if set up incorrectly, can cause strange interactions. Skills can interrupt any active skill ***that is part of the same EntityStateMachine*** with a lower 'level' of InterruptPriority. An easy way to remember which is which is through 'attacking' and 'defending':

**SkillDef InterruptPriority:** The 'Attacking' InterruptPriority.  
![](https://i.imgur.com/JfbkOQZ.png)  

**Code InterruptPriotiy:** The 'Defending' InterruptPriority.  
![](https://i.imgur.com/9WN2Nfx.png)  

#### *Priority level (lowest to highest): Any < Skill < PrioritySkill < Pain < Frozen < Vehicle < Death*  

If the 'Attacking' InterruptPriority is the same or higher than the 'Defending' currently active skill, the defending skill will be interrupted and the attacking skill will activate. This can potentially include interrupting itself, so make sure the SkillDef priority is not higher than the Code priority - unless you want it to interrupt itself! 

The above example will cause the `ChargeSwordBeam` skill to interrupt any skill with a 'defending' InterruptPriority of `Any` or `Skill`, which currently includes itself! Make sure to keep InterruptPriority in mind when working on skills, and be sure to test any `Secondary` or `Utility` skills with `Backup Magazines` and `Hardlight Afterburners`, respectively!

# Tags and Layers

### Tags

| Tag            | Description |
|----------------|-------------|
| Respawn        | Unity Default. Unused by RoR2 (?).           |
| Finish         | Unity Default. Unused by RoR2 (?).           |
| EditorOnly     | Unity Default. Does not appear in-game.            |
| MainCamera     | Unity Default. Used by primary Scene Camera.            |
| Player         | Unity Default. Base GameObject of a player's Body Prefab must have this tag.            |
| GameController | Unity Default. Unused by RoR2 (?).           |
| Colored        | Unused by RoR2 (?).            |
| BulletCollide  | Unused by RoR2 (?).            |
| InitialBurst   | Unused by RoR2 (?).            |
| Chest          | Unused by RoR2 (?).            |
| CamAttachPoint | Unused by RoR2 (?).            |

*Please contact me on discord if you know if/how these tags are used!*

### Layers
Layers have specific collision reactions, shown below in the screenshot or through `Edit/Project Settings > Physics`.  
**DO NOT EDIT LAYER SETTINGS.**

![Risk of Rain 2 Layer Settings](https://i.imgur.com/XGxYQgZ.png)  
*Screenshot has been edited for ease of reading.

| Layer                            | Description |
|----------------------------------|-------------|
| 1: TransparentFX                 | Unity Default. Visual effects like Lens Flares will appear through GameObjects on this layer.            |
| 2: IgnoreRaycast                 | Unity Default. `Raycasts` ignore GameObjects with this layer.           |
| 4: Water                         | Unity Default. Used by Water effects.            |
| 5: UI                            | Unity Default. Used by UI that is attached to the screen directly.            |
| 8: FakeActor                     | (?)            |
| 9: NoCollision                   | For non-static colliders that do not interact with World layer GameObjects.           |
| 10: Pickups                      | Used by pickup objects. Collides with World and Default (players).            |
| 11: World                        | For static world meshes within the environment.            |
| 12: EntityPrecise                | GameObjects with a `HurtBox`, such as the MainHurtbox of a body.            |
| 13: Debris                       | Used by dropped effects, such as gold from `Ghor's Tome` or ammo packs from the `Bandolier`. Also used on dropped items. Does not interact with players - for that, use `Pickups`.            |
| 14: Projectile                   | Used by all Projectiles.            |
| 15: CollideWith CharacterHullOnly | Collides with Characters only.            |
| 16: ManualRender                 | (?)            |
| 17: Ragdoll                      | GameObjects that are refernced in the `RagdollComponent` of a body.            |
| 18: NoDraw                       | (?)            |
| 19: PrefabBrush                  | (?)            |
| 20: PostProcess                  | Primary Post-Process layer. GameObjects with PostProcess effects must use this layer.           |
| 21: UI, WorldSpace               | Used by diegetic UI that have a physical place in the world instead of the screen.            |
| 22: PlayerBody                   | Assigned automatically in-game.            |
| 23: EnemyBody                    | Assigned automatically in-game.            |
| 24: TriggerZone                  | Colliders that have Trigger enabled.            |

*Please contact me on discord if you know if/how these tags are used!*

# Deployables
Deployables are a type of GameObject that has the Deployable component attached, and is usually in the form of a Projectile or Body. There are a limited number of DeployableSlots, each with a hard-coded limit to them. Below is a list of each Slot and it's limit. You can add a custom DeployableSlot through R2API.

**It is *Strongly* recommended to make use of R2API's `DeployableAPI` to add your own.**

***=Do not use this slot, as it is used by an item or equipment.**

| DeployableSlot                   | Limit                                                                                                     |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------|
| **EngiMine**             | Secondary max stock. Otherwise, 4.  |     
| **EngiTurret** | 2. 3 if using a Lysate Cell. |
| **BeetleGuardAlly*** | Number of `Queen's Gland` items you have. Doubled by Swarm Artifact. |
| **EngiBubbleShield** | 1. |
| **LoaderPylon** | 3. |
| **EngiSpiderMine** | Secondary max stock. Otherwise, 4. |
| **RoboBallMini*** | 3. Used by the `Defensive Microbots` item.|
| **ParentPodAlly*** | Number of `Ancestral Incubator` items you have. Doubled by Swarm Artifact. |
| **ParentAlly*** | Number of `Ancestral Incubator` items you have. Doubled by Swarm Artifact. |
| **PowerWard*** | 1. Used by the `Mercurial Rachis` lunar item. |
| **CrippleWard*** | 5. Used by the `Effigy Of Grief` lunar item.|
| **DeathProjectile*** | 3. Used by the `Forgive Me Please` equipment. |
| **RoboBallRedBuddy*** | 1. Doubled by Swarm Artifact. Used by the `Empathy Cores` item. |
| **RoboBallRedBuddy*** | 1. Doubled by Swarm Artifact. Used by the `Empathy Cores` item. |



# Editor Addons
A list of various editor utilities included within the ThunderHenry project and a short explanation of their use.

## SerializableEntityState Editor script
Created by: KingEnderBrine

An editor script that provides a dropdown selection for any SerializableEntityState variable in the Inspector. This makes selecting a relevant SkillState for survivors and other bodies much easier. Contained within the `Editor` folder of the Unity Assets folder.

`Note: There is a bug that displays all dropdowns with the same value (if multiple are displayed at once). Check the actual variable name to see what is currently selected.`

## PrefabReferencePropertyDrawer
Created by: Ghor

**`NOTE: PrefabReferencePropertyDrawer is not meant to be distributed at this time. As such, it has been removed from the project for now. We must wait until Hopoo (or Ghor) has officially released the script under a License. This script is required in order to create SkinDefs properly.`**

An editor script that allows you to reference GameObjects contained inside a Prefab within ScriptableObjects and other locations. Required if you want to correctly set up a SkinDef with a ScriptableObject for your survivor. Allows you to drag and drop a GameObject from inside a Prefab to a ScriptableObject or other reference outside of said prefab. Contained within the `Editor` folder of the Unity Assets folder.

## UnlockableDef Creator
Created by: PassivePicasso (Twiner)

An editor script that adds a Create Asset right click option (Create > RoR2 > UnlockableDef) for creating UnlockableDefs. This isn't provided by default, and is the only way to create an UnlockableDef ScriptableObject. Contained within the `Editor` folder of the Unity Assets folder.