# MiscUtil Script Documentation

## Overview

MiscUtil is a utility script for Skyrim that provides a collection of helpful functions for game developers and modders. The script contains various functions categorized into different areas of functionality:

- Cell scanning functions for finding objects, NPCs, and faction members
- Camera manipulation functions for controlling the free camera
- File system utilities for reading, writing, and finding files
- Miscellaneous utility functions for console output and race identification

This script provides native implementations for most functions, allowing access to capabilities not directly available through standard Papyrus scripting.

## Function Categories

### Cell Scanning Functions

These functions allow scanning the current cell to find various game objects within a specified radius.

#### Object Scanning

```papyrus
ObjectReference[] function ScanCellObjects(int formType, ObjectReference CenterOn, float radius = 0.0, Keyword HasKeyword = none) global native
```

**Description:** Scans the current cell for objects of a specific form type within a given radius.

**Parameters:**
- `formType`: The form type ID to search for
- `CenterOn`: The reference point for the search
- `radius`: The search radius (0.0 searches the entire cell)
- `HasKeyword`: Optional keyword filter

**Returns:** An array of ObjectReferences matching the search criteria

**Notes:** Keyword searches may be unpredictable, testing is recommended before use.

#### NPC Scanning

```papyrus
Actor[] function ScanCellNPCs(ObjectReference CenterOn, float radius = 0.0, Keyword HasKeyword = none, bool IgnoreDead = true) global native
```

**Description:** Scans the current cell for NPCs within a given radius.

**Parameters:**
- `CenterOn`: The reference point for the search
- `radius`: The search radius (0.0 searches the entire cell)
- `HasKeyword`: Optional keyword filter
- `IgnoreDead`: Whether to exclude dead NPCs from results (default: true)

**Returns:** An array of Actors matching the search criteria

**Notes:** Keyword searches may be unpredictable, testing is recommended before use.

```papyrus
Actor[] function ScanCellNPCsByFaction(Faction FindFaction, ObjectReference CenterOn, float radius = 0.0, int minRank = 0, int maxRank = 127, bool IgnoreDead = true) global native
```

**Description:** Scans the current cell for NPCs belonging to a specific faction within a given radius.

**Parameters:**
- `FindFaction`: The faction to search for
- `CenterOn`: The reference point for the search
- `radius`: The search radius (0.0 searches the entire cell)
- `minRank`: Minimum faction rank (default: 0)
- `maxRank`: Maximum faction rank (default: 127)
- `IgnoreDead`: Whether to exclude dead NPCs from results (default: true)

**Returns:** An array of Actors matching the search criteria

#### Legacy Functions

```papyrus
Actor[] function ScanCellActors(ObjectReference CenterOn, float radius = 5000.0, Keyword HasKeyword = none) global
```

**Description:** Legacy function for backward compatibility with v3.2. Calls ScanCellNPCs internally.

**Parameters:**
- `CenterOn`: The reference point for the search
- `radius`: The search radius (default: 5000.0)
- `HasKeyword`: Optional keyword filter

**Returns:** An array of Actors matching the search criteria

### Camera Functions

These functions provide control over Skyrim's free camera mode.

#### Camera Control

```papyrus
function ToggleFreeCamera(bool stopTime = false) global native
```

**Description:** Toggles the free camera mode on or off.

**Parameters:**
- `stopTime`: Whether to stop game time while in free camera mode (default: false)

```papyrus
function SetFreeCameraSpeed(float speed) global native
```

**Description:** Sets the movement speed of the free camera.

**Parameters:**
- `speed`: The movement speed value

```papyrus
function SetFreeCameraState(bool enable, float speed = 10.0) global native
```

**Description:** Sets the free camera state and optionally adjusts its speed.

**Parameters:**
- `enable`: Whether to enable or disable the free camera
- `speed`: The movement speed value when enabling (default: 10.0)

### File System Functions

These functions provide access to the file system for reading, writing, and locating files.

#### File Operations

```papyrus
string[] function FilesInFolder(string directory, string extension="*") global native
```

**Description:** Gets an array of files in a given directory with the specified extension.

**Parameters:**
- `directory`: The directory path relative to the Skyrim root folder
- `extension`: The file extension to filter by (default: "*" for all files)

**Returns:** An array of file names

**Examples:**
- `FilesInFolder(".")` - Get all files in root Skyrim folder
- `FilesInFolder("data/meshes", ".nif")` - Get all .nif mesh files in the data/meshes folder

```papyrus
string[] function FoldersInFolder(string directory) global native
```

**Description:** Gets an array of subdirectories in a given directory.

**Parameters:**
- `directory`: The directory path relative to the Skyrim root folder

**Returns:** An array of folder names

```papyrus
bool function FileExists(string fileName) global native
```

**Description:** Checks if a file exists.

**Parameters:**
- `fileName`: The file path relative to the Skyrim root folder

**Returns:** True if the file exists, false otherwise

**Example:**
- `FileExists("data/meshes/example.nif")`

#### File Content Operations

```papyrus
string function ReadFromFile(string fileName) global native
```

**Description:** Reads the content of a file as a string.

**Parameters:**
- `fileName`: The file path relative to the Skyrim root folder

**Returns:** The content of the file as a string

**Warning:** Not intended for large files

```papyrus
bool function WriteToFile(string fileName, string text, bool append = true, bool timestamp = false) global native
```

**Description:** Writes text to a file.

**Parameters:**
- `fileName`: The file path relative to the Skyrim root folder
- `text`: The content to write
- `append`: Whether to append to the file or overwrite it (default: true)
- `timestamp`: Whether to include a timestamp (default: false)

**Returns:** True if successful, false otherwise

### Miscellaneous Functions

Various utility functions that don't fit into other categories.

#### Console and Debug

```papyrus
function PrintConsole(string text) global native
```

**Description:** Prints text to the game console.

**Parameters:**
- `text`: The text to print

#### Race Information

```papyrus
string function GetRaceEditorID(Race raceForm) global native
```

**Description:** Gets the editor ID of a race form.

**Parameters:**
- `raceForm`: The race form

**Returns:** The editor ID as a string

```papyrus
string function GetActorRaceEditorID(Actor actorRef) global native
```

**Description:** Gets the editor ID of an actor's race.

**Parameters:**
- `actorRef`: The actor reference

**Returns:** The race editor ID as a string

#### Deprecated Functions

```papyrus
function SetMenus(bool enabled) global native
```

**Description:** Sets HUD on/off - NOT CURRENTLY WORKING IN SKYRIM SPECIAL EDITION

**Parameters:**
- `enabled`: Whether to enable or disable menus

```papyrus
float function GetNodeRotation(ObjectReference obj, string nodeName, bool firstPerson, int rotationIndex) global
```

**Description:** REMOVED in v2.9. Previously used to get node rotation.

```papyrus
function ExecuteBat(string fileName) global
```

**Description:** REMOVED in v2.9. Previously used to execute bat console commands.
