# MiscUtil.psc Documentation

## Overview

MiscUtil is a Papyrus script for Skyrim that provides various utility functions, including cell scanning, camera controls, file operations, and other miscellaneous functions to enhance scripting capabilities.

## Cell Scanning Functions

### Object and NPC Scanning

| Function | Description |
|----------|-------------|
| `ObjectReference[] ScanCellObjects(int formType, ObjectReference CenterOn, float radius = 0.0, Keyword HasKeyword = none)` | Scans the current cell for objects of a given form type within radius. Returns all matching objects, optionally filtered by keyword. |
| `Actor[] ScanCellNPCs(ObjectReference CenterOn, float radius = 0.0, Keyword HasKeyword = none, bool IgnoreDead = true)` | Scans the current cell for NPCs (actors) within radius. Returns all matching actors, optionally filtered by keyword and living status. |
| `Actor[] ScanCellNPCsByFaction(Faction FindFaction, ObjectReference CenterOn, float radius = 0.0, int minRank = 0, int maxRank = 127, bool IgnoreDead = true)` | Scans the current cell for NPCs of a specific faction, optionally filtered by rank range and living status. |
| `Actor[] ScanCellActors(ObjectReference CenterOn, float radius = 5000.0, Keyword HasKeyword = none)` | Legacy function (v3.3) - Calls ScanCellNPCs with IgnoreDead=true for backwards compatibility. |

## Camera Functions

| Function | Description |
|----------|-------------|
| `ToggleFreeCamera(bool stopTime = false)` | Toggles the freefly camera mode. |
| `SetFreeCameraSpeed(float speed)` | Sets the movement speed of the freefly camera. |
| `SetFreeCameraState(bool enable, float speed = 10.0)` | Enables or disables freefly camera mode and sets its speed. |

## File Operations

### File and Folder Management

| Function | Description |
|----------|-------------|
| `string[] FilesInFolder(string directory, string extension="*")` | Returns an array of files in the specified directory with matching extension. |
| `string[] FoldersInFolder(string directory)` | Returns an array of subfolders in the specified directory. |
| `bool FileExists(string fileName)` | Checks if a file exists at the specified path. |

### File Reading and Writing

| Function | Description |
|----------|-------------|
| `string ReadFromFile(string fileName)` | Reads the content of a file as a string. Not recommended for large files. |
| `bool WriteToFile(string fileName, string text, bool append = true, bool timestamp = false)` | Writes text to a file, with options to append or include a timestamp. |

## Miscellaneous Functions

| Function | Description |
|----------|-------------|
| `PrintConsole(string text)` | Prints text to the Skyrim console. |
| `GetRaceEditorID(Race raceForm)` | Gets the editor ID of a race form. |
| `GetActorRaceEditorID(Actor actorRef)` | Gets the editor ID of an actor's race. |
| `SetMenus(bool enabled)` | Sets HUD on/off (not currently working in Skyrim Special Edition). |

## Deprecated Functions

The following functions are deprecated and should not be used in new scripts:

| Function | Status |
|----------|--------|
| `float GetNodeRotation(ObjectReference obj, string nodeName, bool firstPerson, int rotationIndex)` | Removed in v2.9. Returns 0.0 and logs a stack trace. |
| `ExecuteBat(string fileName)` | Removed in v2.9. Does nothing but logs a stack trace. |

## Usage Notes

1. When using cell scanning functions:
   - Setting `radius` to 0.0 searches the entire cell
   - Setting `radius` to a positive value restricts search distance from the reference point
   - Keyword filtering may be unpredictable; test thoroughly

2. File paths are relative to the root Skyrim folder (where skyrim.exe is located):
   - `"."` refers to the root Skyrim folder
   - `"data/meshes"` refers to the `<root>/data/meshes` folder

3. Camera functions are useful for creating cinematic sequences or custom camera behaviors

4. The `ScanCellActors` function is maintained for backward compatibility but new scripts should use `ScanCellNPCs` instead
