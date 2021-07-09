This is a page that will describe the various ScriptableObjects ThunderKit gives access to, specifically in relation to Survivor Creation.

# Definitions

**SurvivorDef**  
`ThunderHenry example: ThunderHenry/Definitions/ThunderHenryDef`  
The actual definition of the survivor - determines what appears on the survivor selection menu in the lobby. `BodyPrefab (Prefab to be used in-game)` and `DisplayPrefab (Prefab to be used in Survivor Select)` are the most important variables here. The referenced `BodyPrefab` must be in the `SerializedContentPack`. `Tokens` are used to fill out relevant information, like the Name, Description and Outro text. `PrimaryColour` determines the UI colouration in the Survivor Select screen. `DesiredSortPosition` determines where in the list the survivor is located, 13 being the last of the vanilla survivors (as of the Anniversary Update).