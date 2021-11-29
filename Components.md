# Notice
This is a not a comprehensive list, and does not contain every component usable within RoR2. It is reccomended to explore a decompiled project with [GameImporter](https://github.com/risk-of-thunder/R2Wiki/wiki/Asset-Extraction-using-Thunderkit-&-GameImporter) to discover how RoR2 uses it's components!

## Contents
- [Unity Events](#unity-events)
- [Player Body Components](#player-body-components)
    + [Body Prefab Components](#body-prefab-components)
    + [Body mdl Components](#body-mdl-components)
- [Projectile Components](#projectile-components)
    + [General Components](#general-components)
    + [Movement and Target Components](#movement-and-target-components)
    + [Damage Components](#damage-components)
- [Ghost Components](#ghost-components)
- [Miscellaneous Components](#miscellaneous-components)
    + [Visual Miscellaneous Components](#visual-miscellaneous-components)
    + [Gameplay Miscellaneous Components](#gameplay-miscellaneous-components)

# Unity Events
Many components have variables called `UnityEvents`, which were difficult to work with before ThunderKit. `UnityEvents` are effectively custom commands that are triggered upon the activation of said UnityEvent. These commands can range from the activation of a GameObject, to the calling of a method within another component and more. They are extremely versatile, and should be kept in mind when working with things like Projectiles. 

[IMAGE HERE, Bandit2ShivProjectile]

The `ScriptableObject` [`GlobalEventMethodLibrary`]() can be created within a project and used to activate global functions within `UnityEvents`, such as skipping a stage, ending the run, or logging a message.

| Component                   | Description                                                                                                     |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------|
| **Event Functions** | Useful GameObject related functions that can be activated by other `UnityEvents`. |
| **Delayed Event** | Activates the `UnityEvent` after a set duration. |
| **Awake Event** | `UnityEvent` activates on Awake. |
| **Start Event** | `UnityEvent` activates on Start. |
| **On Enable Event** | `UnityEvent` activates when component's GameObject is enabled. |
| **On Disable Event** | `UnityEvent` activates when component's GameObject is disabled. |
| **Projectile Impact Event Caller** | Activates when GameObject's `OnProjectileImpact` is called.|
| **Bool Event Splitter** | Method should be called manually by another `UnityEvent`, requiring a bool input. Activates `UnityEvent` `True` or `False` depending on bool.|
| **Event On Body Deaths** | `UnityEvent` activates whenever a character dies. |
| **On Player Enter Event** | `UnityEvent` activates when player enters a collider with `trigger` set to true.|
| **On Particle End Event** | `UnityEvent` activates when a Particle of a specified system ends.|
| **Run Event Flag Response** | Checks if an `EventFlag` is set or not within the `Run.instance` on Awake. UnityEvents for flag `Set` or `Unset` |

# Player Body Components
A list of components used within ThunderHenry with a short description of each. Not all components are required for AI controlled BodyPrefabs, but *are* required for player BodyPrefabs.

### Body Prefab Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/ThunderHenryBody`

**There are other Components that can be attached to the BodyPrefab but are not used in ThunderHenry. Feel free to follow the [Asset Extraction tutorial](https://github.com/risk-of-thunder/R2Wiki/wiki/Asset-Extraction-using-Thunderkit-&-GameImporter) by Nebby to create a decompiled unity version of Risk Of Rain 2, which will allow you to view all vanilla body prefabs and their components in `Assets/Resources/Prefabs/CharacterBodies`.**

| Component                   | Description                                                                                                     |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------|
| **Character Body***             | The core of a BodyPrefab, this is where you define the character's stats and other variables.                   |
| **Character Motor***           | Used to control motion of the Body, you can set your character's Mass and Air Control here.                     |
| **Character Direction***        | While CharacterMotor is for positions, `CharacterDirection` is used for rotation and turn speed.                |
| **Kinematic Character Motor***   | Provides more in-depth physics and motion.                                                                      |
| **Character Network Transform*** | Provides information on player's transform to the network, for positioning in multiplayer.                      |
| **Camera Target Params***        | For holding info on how the Camera should behave through a `CharacterCameraParams`.                             |
| **Model Locator***               | Provides an easy way to get the `mdlHenry` and `ModelBase` GameObject through code.                             |
| **Input Bank Test***            | Handles input from the player, like keybinds. Also holds information like aiming.                               |
| **Health Component***            | Handles damage, healing and other health related effects.                                                       |
| **Team Component***             | Set the 'Team' of a player, for handling AI interactions and friendly fire.                                     |
| **Equipment Slot***             | Holds the Equipment the player picks up, and handles equipment related code.                                    |
| **Interaction Driver***         | Handles player Interaction input with items and interactibles (like portals, newt altars, etc).                 |
| **Interactor***               | Handles radius and interaction targeting. Also calls the interaction with the target itself.                    |
| **Set State On Hurt***          | Handles character states when receiving damage (freeze, stun, etc).                                             |
| **Character Death Behaviour***  | Controls what happens on Death. `DeathState` should be used to enable Ragdoll.                                  |
| **Network State Machine***      | Handles State Machines on the character in relation to the network.                                             |
| **Sfx Locator***                 | Holds sound strings for death, landing, etc.                                                                    |
| **Skill Locator***               | Contains all of the `GenericSkill` Families for primary, secondary, etc. Also location for Passive skill setting.|
| **Entity State Machine***       | Each named `EntityStateMachine acts` as a container for `EntityStates` (Skills). `EntityStates` that share the same `EntityStateMachine` can interrupt one another depending on the `EntityStates` `InterruptPriority` variable.                                  |
| **Generic Skill***              | Skill Family container for use with Skill States. Displays in lobby loadout selection. Usually multiple `GenericSkills`, one for each `SkillFamily` (Primary, Secondary, etc)                          |
| **HenryController**            | A custom component (HenryController.cs in Scripts/Components) for handling extra visuals.                       |

***Required for a player `BodyPrefab` to function.**


### Body mdl Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/ThunderHenryBody > mdlHenry`
| Component              | Description                                                                                        |
|------------------------|----------------------------------------------------------------------------------------------------|
| **Character Model***        | Contains renderer info and item display info. Last entry in `BaseRendererInfos` must be the body model. |
| **Model Skin Controller***  | Holds all `SkinDefs` relating to the Survivor, including default skin.                               |
| **Dynamic Bone***           | Local physics simulation on the character. For Henry, it's the bandana on his head. GameObjects for local collisions must have `DynamicBoneCollider`                |
| **Footstep Handler***       | For the footstep sound and dust effect when walking/running.                                       |
| **Animation Events***       | Handles triggers within animations, allowing animations to cause sounds or spawn prefabs.          |
| **Ragdoll Controller***     | Settings for when the player Ragdolls (on death). All Bones must have RigidBody and Collider.      |
| **Aim Animator***           | Settings for 'Aiming animation', `AimPitch` and `AimYaw` layers in the `animHenry` controller.                  |
| **Model Panel Parameters*** | Holds Camera and Focus offset transforms.                                                          |
| **Hurt Box Group***         | Contains character `HurtBoxes` - colliders for damage related effects.                               |
| **Hit Box Group***          | Contains `HitBoxes` for attacks (usaully melee). Size of `Hitbox` determines area of attack.          |
| **Child Locator***          | Used to locate various parts of the prefab through code.                                           |

***Required for a player `BodyPrefab` to function.**

# Projectile Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/Prefabs/Projectiles/HenryBombProjectile`  

A list of Components useful for Projectiles.

### General Components
| Component                           | Description                                                                                   |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| **Projectile Controller***           | The main projectile component, contains the Ghost used for projectile visuals. If you enable `AllowPrediction`, the projectile's `NetworkIdentity` must have `LocalPlayerAuthority` set to true.                |
| **Network Identity***                | Required for networking/multiplayer related aspects.                                          |
| **Projectile Network transform***    | Helps transmit the location of the projectile to other network connections.                   |
| **Team Filter***                     | For controlling which team the projectile is on, for deciding which targets to damage or not. Projectiles that use this has its team filter set to match the owner's team. |
| **Rigidbody*** | Required to enable projectile movement. |
| **Projectile Character Controller** | Requires a `CharacterController`, travels forward with terrain collision.                       |
| **Projectile Stick On Impact**      | Attaches projectile to whatever it hits. Triggers a `UnityEvent` upon sticking.                        |
| **Projectile Impale On Enemy** | Spawns a prefab at the impact location on `ProjectileImpact`. |
| **Projectile Fuse** | Activates `UnityEvent` after certain duration, but only usable with projectiles. Fuse automatically starts on projectile creation. |
| **Projectile Fire Effects** | Preiodically spawns a visual effect within an offset. |
| **Projectile Fire Children** | Fires `X` child projectiles over `Y` duration. |
| **Projectile Deploy To Owner** | Adds the `Deployable` component of a Projectile to the owner's `DeployableSlot`, if able.  |
| **Projectile Mage Firewall Controller** | Requires a prefab with a `ProjectileMageFirewallWalkerController` component. Source of the `FireWall`. |
| **Projectile Mage Firewall Walker Controller** | Creates projectile prefabs at a set rate along a line. |
| **Projectile Grapple Controller** | Grapples the creator to the projectile, allowing swinging. Example: Loader's `Grapple Fist`. |


***Required for a Projectile to function.**

### Movement and Target Components
| Component                                | Description                                                                                           |
|------------------------------------------|-------------------------------------------------------------------------------------------------------|
| **Projectile Simple**               | A simple movement component, travels forwards in a fixed direction.                           |
| **Boomerang Projectile** | Gives the Projectile a boomerang type return after a duration or upon projectile impact, whatever occurs first. Example: `Sawmerang` equipment projectile. |
| **Missile Controller**                   | Requires a `QuaternionPID` component. Controls movement of the projectile to match that of a Missile. |
| **Projectile Target Component**          | Required by other Target related Components.                                                          |
| **Projectile Directional Target Finder** | Searches and obtains a target within a cone. Has `UnityEvents` upon target acquisition or loss.       |
| **Projectile Sphere Target Finder** | The same as `ProjectileDirecitonalTargetFinder`, but using a Sphere instead of a Cone. |
| **Projectile Steer Towards Target**      | Turns the projectile towards a target, if any. Requires a `ProjectileTargetComponent`. |

### Damage Components
| Component                           | Description                                                                                |
|-------------------------------------|--------------------------------------------------------------------------------------------|
| **Projectile Damage**               | Required if you're dealing damage of some sort - this is where you set the DamageType.     |
| **Projectile Single Target Impact** | A simple impact component that damages the first target hit.                               |
| **Projectile Impact Explosion**     | The standard AoE damage component, damages all enemis in a radius on impact.               |
| **Projectile Explosion** | Similar to Impact Explosion, but must be triggered manually (through the use of a UnityEvent, for example).|
| **Projectile Damage Trail**         | Attaches a prefab with a `DamageTrail` component, and controls it.                         |
| **Damage Trail**                    | Applies damage within a radius over time - used by prefabs within `ProjectileDamageTrail`. |
| **Projectile Proximity Beam Controller** | Uses a `LightningOrb` to damage actors within a radius periodically. |
| **Projectile Dot Zone** | Creates a Damage Over Time zone with a radius - damages players inside periodically. |
| **Projectile Overlap Attack** | Damages targets that enter the `HitBoxGroup`. Does not destroy on impact. |
| **Projectile Interval Overlab Attack** | Preiodically damages targets inside a `HitBoxGroup`. `procCoefficient` is hard coded to 0, so the attack will never inflict any damageType debuff (freeze, bleed, etc). |
| **Projectile Funball Behaviour** | An AoE attack after a 'fuse' timer. Used within the Spite artifact. |
| **Radial Force** | Pulls characters inside and applies damage based on the force. |
| **Hook Projectile Impact** | Similar to `ProjectileSingleTargetImpact`, but pulls enemies hit by it towards the projectile's owner. |
| **Projectile Parent Tether** | Example: `Stone Titan` boss's laser attack. Creates an effect using a prefab (prefab must have a `ChildLocator` and `LaserEnd` transform inside the locator. Periodically fires bullet attacks wherever it hits. |
| **Projectile Inflict Timed Buff** | Doesn't deal direct damage, but adds a BuffDef for a certain duration when damage is dealt. |



# Ghost Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/Prefabs/Ghosts/HenryBombGhost`

Components relating to the Projectile Ghost, the visual aspect of a Projectile. They usually have no gameplay related components, and instead represent the visuals of a projectile.

| Component                           | Description                                                                                |
|-------------------------------------|--------------------------------------------------------------------------------------------|
| **Projectile Ghost Controller*** | All Prefabs that will be used as Projectile Ghosts must have a `ProjectileGhostController`. |
| **VFX Attributes**               | All GameObjects with visual effects (Particles) must have a `VFXAttributes` component.     |
| **Detach Particle On Destroy and End Emission** | Disconnects the particle and ends emmission, allowing a particle effect to finish more 'naturally' instead of suddenly disappearing. |
| **Detach Trail On Destroy** | Detaches any `TrailRenderers` listed when Destroyed.
| **Tether VfX** | Makes the prefab a Tether. Requres an `AnimateShaderAlpha`. |
| **Tether Vfx Origin** | Creates the specified Tether prefab with a `TetherVfx` and handles it's transform. |
| **Winch Control** | Attaches a Transform within the GameObject to ghost parent's `AttachmentString` transform. Ghost parent projectile must have `ModelLocator` and `ChildLocator`, latter of which must have an entry that matches `AttachementString` |

***Required for a ProjectileGhost to function.**

# Miscellaneous Components
Components that can be used in multiple locations and don't fit in with a set category..

### Visual Miscellaneous Components
Components that have a noticable visual focus, such as movement or appearance.
| Component                           | Description                                                                                |
|-------------------------------------|--------------------------------------------------------------------------------------------|
| **Effect Component** | Used to apply `EffectData` to any visual effect GameObject. This component is used for most visual effects that are not projectile ghosts, and is required in order to spawn an effect with `EffectManager.SpawnEffect()`. |
| **Shake Emitter**                   | Creates a camera shake near the projectile.                                                |
| **Apply Torque On Start**           | Applies a spin to the GameObject upon start.                                               |
| **Velocity Random On Start** | Selects a random velocity within a range and cone upon start. |
| **Align To Normal** | Aligns the GameObject the angle of the ground below the projectile. |
| **Rotate Around Axis** | Rotates the GameObject around a specified axis. |
| **RotateObject** | Rotates GameObject at a set speed. |
| **MaintainRotation** | Keeps the transform's rotation set to a specified angle. |
| **Interpolated Transform**          | 'Smooths out' movement for a projectile.                                                   |
| **Interpolated Transform Updater**  | Second component for the `InterpolatedTransform` component.                                |
| **Flicker Light** | Flickers a light based on a `sin` wave. |
| **Object Scale Curve** | Scales the Object over a specified duration with a `Curve`. |
| **Anti Gravity Force** | Applies a constant upwards force, counteracting gravity. Used to make GameObjects feel more floaty. |
| **Begin Rapidly Activating and Deactivating** | Effectively a blinking toggle. Best not to use this on GameObjects with lots of children, or have the Blink Frequency too high. |
| **Destroy On Unseen** | Destroys a GameObject upon leaving the camera's view. |

### Gameplay Miscellaneous Components
Components that have mechanical/background effect.
| Component                           | Description                                                                                |
|-------------------------------------|--------------------------------------------------------------------------------------------|
| **Deployable** | Makes the GameObject a 'Deployable', meaning there's a limited number of instances allowed at once per character. List of maximum DeployablesSlot values [here](https://github.com/Vale-X/Thunderkit-Henry/wiki/Miscellaneous#deployables). `On Undeploy()` `UnityEvent` must kill/destroy the GameObject. ***Use R2API's `DeployableAPI` to add a custom Deployable slot.***|
| **Buff Ward** | Creates an area that applies a `BuffDef` to any `CharacterBody` inside that matches the `TeamFilter`. |
| **QuaternionPID** | Rotation similar to a real life drone - good for floating projectiles or bodies. |
| **VectorPID** | Motion (such as Torque or Force) similar to a Drone. |
| **Disable Collisions Between Colliders** | Disables collision between two groups of colliders on Start. |
| **Team Filter** | Holder for a TeamIndex, can be used to filter out bodies of a certain type. |
| **Assign Team Filter To Team Component** | Does what it says in the name, on Start.|
| **Generic Display Name Provider** | Container for a display name token variable. |
