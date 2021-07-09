# Editor Addons
A list of various editor utilities included within the ThunderHenry project and a short explanation of their use.

## SerializableEntityState Editor script
Created by: KingEnderBrine

An editor script that provides a dropdown selection for any SerializableEntityState variable in the Inspector. This makes selecting a relevant SkillState for survivors and other bodies much easier. Contained within the `Editor` folder of the Unity Assets folder.

## PrefabReferencePropertyDrawer
Created by: Ghor

**`NOTE: PrefabReferencePropertyDrawer is not meant to be distributed at this time. As such, it has been removed from the project for now. We must wait until Hopoo (or Ghor) has officially released the script under a License.`**

An editor script that allows you to reference GameObjects contained inside a Prefab within ScriptableObjects and other locations. Required if you want to correctly set up a SkinDef with a ScriptableObject for your survivor. Allows you to drag and drop a GameObject from inside a Prefab to a ScriptableObject or other reference outside of said prefab. Contained within the `Editor` folder of the Unity Assets folder.

## UnlockableDef Creator
Created by: PassivePicasso (Twiner)

An editor script that adds a Create Asset right click option (Create > RoR2 > UnlockableDef) for creating UnlockableDefs. This isn't provided by default, and is the only way to create an UnlockableDef ScriptableObject. Contained within the `Editor` folder of the Unity Assets folder.