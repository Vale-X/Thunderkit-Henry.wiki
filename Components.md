# Body Components
A list of components used within ThunderHenry with a short description of each.

### Body Prefab Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/ThunderHenryBody`
* **`Rigidbody and Capsule Component:`** Required for the character to have Physics, Collision, and be targetable by enemies.
* **`Character Body:`** The core of a BodyPrefab, this is where you define the character's stats and other variables.
* **`Character Motor:`** Used to control motion of the Body, you can set your character's Mass and Air Control here.
* **`Character Direction:`** While CharacterMotor is for positions, `Character Direction` is used for rotation and turn speed.
* **`Kinematic Character Motor:`** Provides more in-depth physics and motion.
* **`Character Network Transform:`** Provides information on player's transform to the network, for positioning in multiplayer.
* **`Camera Target Params:`** For holding info on how the Camera should behave through a `CharacterCameraParams`.
* **`Model Locator:`** Provides an easy way to get the `mdlHenry` and `ModelBase` GameObject through code.
* **`Input Bank Test:`** Handles input from the player, like keybinds. Also holds information like aiming.
* **`Health Component:`** Handles damage, healing and other health related effects.
* **`Team Component:`** Set the 'Team' of a player, for handling AI interactions and friendly fire.
* **`Equipment Slot:`** Self Explanatory. Holds the Equipment the player picks up, and handles equipment related code.
* **`Interaction Driver:`** Handles player Interaction input with items and interactibles (like portals, newt altars, etc).
* **`Interactor:`** Handles radius and interaction targeting. Also calls the interaction with the target itself.
* **`Set State On Hurt:`** Handles character states when receiving damage (freeze, stun, etc).
* **`Character Death Behaviour:`** Controls what happens on Death. `DeathState` should be used to enable Ragdoll.
* **`Network State Machine:`** Handles State Machines on the character in relation to the network.
* **`Sfx Locator:`** Holds sound strings for death, landing, etc.
* **`Skill Locator:`** Contains all of the GenericSkill Families for primary, secondary, etc. Also location for Passive skill setting.
* **`Entity State Machine:`** Each named EntityStateMachine acts as a 'holder' for EntityStates (Skills).
* **`Generic Skill:`** Skill Family container for use with Skill States. Displays in lobby loadout selection.
* **`Henry Controller:`** A custom component (`HenryController.cs` in `Scripts/Components`) for handling extra visuals.

### Body mdl Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/ThunderHenryBody > mdlHenry`
* **`Character Model:`** Contains renderer info and item display info. Last BaseRendererInfos entry must be the body model.
* **`Model Skin Controller:`** Holds all SkinDefs relating to the Survivor, including default skin.
* **`Dynamic Bone:`** Local physics simulation on the character. For Henry, it's the bandana on his head.
* **`Footstep Handler:`** For the footstep sound and dust effect when walking/running.
* **`Animation Events:`** Handles triggers within animations, allowing animations to cause sounds or spawn prefabs.
* **`Ragdoll Controller:`** Settings for when the player Ragdolls (on death). All `Bones` must have RigidBody and Collider.
* **`Aim Animator:`** Settings for 'Aiming animation', `AimPitch` and `AimYaw` in the `animHenry` controller.
* **`Model Panel Parameters:`** Holds Camera and Focus offset transforms.
* **`Hurt Box Group:`** Contains character HurtBoxes - colliders for damage related effects.
* **`Hit Box Group:`** Contains Hit Boxes for attacks (usaully melee). Size of Hitbox determines area of attack.
* **`Child Locator:`** Used to locate various parts of the prefab through code.

**There are other Components that can be attached to the BodyPrefab but are not used in ThunderHenry. Feel free to follow the [Asset Extraction tutorial](https://github.com/risk-of-thunder/R2Wiki/wiki/Asset-Extraction-using-Thunderkit-&-GameImporter) by Nebby to create a decompiled unity version of Risk Of Rain 2, which will allow you to view all vanilla body prefabs and their components in `Assets/Resources/Prefabs/CharacterBodies`.**

# Projectile Components
**ThunderHenry Example:** `ThunderHenry/HenryAssets/Prefabs/Projectiles/HenryBombProjectile`
A list of Projectile related components.

### Basic Components
* **`NetworkIdentity:`** Required for networking/multiplayer related aspects.
* **`ProjectileController:`** The main Projectile component, contains the Ghost used for projectile visuals.
* **`ProjectileNetworkTransform:`** Helps transmit the location of the projectile to other network connections.
* **`TeamFilter:`** For controlling which `team` the projectile is on, for deciding which targets to damage or not.
* **`Collider:`** Used for basic collision - `SphereCollider` or any other kind of collider can be used.
* **`Rigidbody:`** 
* **`ProjectileSimple:`** A simple movement component, travels forwards in a fixed direction.
* **`ProjectileCharacterController:`** Requires a `CharacterController`, travels forward with terrain collision.
* **`InterpolatedTransform:`** 'Smooths out' movement for a projectile.

### Targeting Components
* **`ProjectileTargetComponent:`** Stores a target variable, used by various other components that require a target.
* **`ProjectileDirectionalTargetFinder:`** Searches for a target within a cone.
* **`ProjectileSteerTowardsTarget:`** Turns the projectile towards a target, if any.

### Damage Components
* **`ProjectileDamage:`** Required if you're dealing damage of some sort - this is where you set the DamageType.
* **`ProjectileSingleTargetImpact:`** A simple impact component that damages the first target hit.
* **`ProjectileImpactExplosion:`** The standard AoE damage component, damages all enemis in a radius on impact.
* **`ProjectileDamageTrail:`** Attaches a prefab with a `DamageTrail` component, and controls it.
* **`DamageTrail:`** Applies damage within a radius over time - used by prefabs within `ProjectileDamageTrail`.
