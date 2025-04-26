# JsonUtil.psc Documentation

## Overview

JsonUtil is a Papyrus script for Skyrim that provides functions for loading, saving, and manipulating data in JSON format. It works similarly to StorageUtil but stores data in external JSON files rather than in-memory storage.

## Basic File Operations

### File Management

| Function | Description |
|----------|-------------|
| `bool Load(string FileName)` | Loads a JSON file into memory. |
| `bool Save(string FileName, bool minify = false)` | Saves any changes to the specified JSON file. Set `minify` to true for compact JSON format. |
| `bool Unload(string FileName, bool saveChanges = true, bool minify = false)` | Unloads a file from memory, optionally saving changes. |
| `bool IsPendingSave(string FileName)` | Checks if the file has unsaved changes. |
| `bool IsGood(string FileName)` | Checks if the file was successfully loaded without JSON parser errors. |
| `string GetErrors(string FileName)` | Returns a formatted error string for any JSON parser errors. |
| `string[] JsonInFolder(string folderPath)` | Returns a list of all .json files in the specified folder. |
| `bool JsonExists(string FileName)` | Checks if a JSON file exists. |

## Value Operations

### Single Values

#### Setting Values

| Function | Description |
|----------|-------------|
| `int SetIntValue(string FileName, string KeyName, int value)` | Sets an integer value. |
| `float SetFloatValue(string FileName, string KeyName, float value)` | Sets a float value. |
| `string SetStringValue(string FileName, string KeyName, string value)` | Sets a string value. |
| `form SetFormValue(string FileName, string KeyName, form value)` | Sets a form reference value. |

#### Getting Values

| Function | Description |
|----------|-------------|
| `int GetIntValue(string FileName, string KeyName, int missing = 0)` | Gets an integer value. |
| `float GetFloatValue(string FileName, string KeyName, float missing = 0.0)` | Gets a float value. |
| `string GetStringValue(string FileName, string KeyName, string missing = "")` | Gets a string value. |
| `form GetFormValue(string FileName, string KeyName, form missing = none)` | Gets a form reference value. |

#### Checking and Removing Values

| Function | Description |
|----------|-------------|
| `bool UnsetIntValue(string FileName, string KeyName)` | Removes an integer value. |
| `bool UnsetFloatValue(string FileName, string KeyName)` | Removes a float value. |
| `bool UnsetStringValue(string FileName, string KeyName)` | Removes a string value. |
| `bool UnsetFormValue(string FileName, string KeyName)` | Removes a form reference value. |
| `bool HasIntValue(string FileName, string KeyName)` | Checks if an integer value exists. |
| `bool HasFloatValue(string FileName, string KeyName)` | Checks if a float value exists. |
| `bool HasStringValue(string FileName, string KeyName)` | Checks if a string value exists. |
| `bool HasFormValue(string FileName, string KeyName)` | Checks if a form reference value exists. |

#### Value Adjustment

| Function | Description |
|----------|-------------|
| `int AdjustIntValue(string FileName, string KeyName, int amount)` | Adjusts an integer value by the specified amount. |
| `float AdjustFloatValue(string FileName, string KeyName, float amount)` | Adjusts a float value by the specified amount. |

## List Operations

### Adding to Lists

| Function | Description |
|----------|-------------|
| `int IntListAdd(string FileName, string KeyName, int value, bool allowDuplicate = true)` | Adds an integer to a list. |
| `int FloatListAdd(string FileName, string KeyName, float value, bool allowDuplicate = true)` | Adds a float to a list. |
| `int StringListAdd(string FileName, string KeyName, String value, bool allowDuplicate = true)` | Adds a string to a list. |
| `int FormListAdd(string FileName, string KeyName, Form value, bool allowDuplicate = true)` | Adds a form reference to a list. |

### Getting and Setting List Values

| Function | Description |
|----------|-------------|
| `Int IntListGet(string FileName, string KeyName, int index)` | Gets an integer from a list. |
| `Float FloatListGet(string FileName, string KeyName, int index)` | Gets a float from a list. |
| `String StringListGet(string FileName, string KeyName, int index)` | Gets a string from a list. |
| `Form FormListGet(string FileName, string KeyName, int index)` | Gets a form reference from a list. |
| `Int IntListSet(string FileName, string KeyName, int index, int value)` | Sets an integer in a list. |
| `Float FloatListSet(string FileName, string KeyName, int index, float value)` | Sets a float in a list. |
| `String StringListSet(string FileName, string KeyName, int index, String value)` | Sets a string in a list. |
| `Form FormListSet(string FileName, string KeyName, int index, Form value)` | Sets a form reference in a list. |

### Removing From Lists

| Function | Description |
|----------|-------------|
| `int IntListRemove(string FileName, string KeyName, int value, bool allInstances = true)` | Removes an integer from a list. |
| `int FloatListRemove(string FileName, string KeyName, float value, bool allInstances = true)` | Removes a float from a list. |
| `int StringListRemove(string FileName, string KeyName, String value, bool allInstances = true)` | Removes a string from a list. |
| `int FormListRemove(string FileName, string KeyName, Form value, bool allInstances = true)` | Removes a form reference from a list. |

### List Insertion and Removal

| Function | Description |
|----------|-------------|
| `bool IntListInsertAt(string FileName, string KeyName, int index, int value)` | Inserts an integer at a specific index. |
| `bool FloatListInsertAt(string FileName, string KeyName, int index, float value)` | Inserts a float at a specific index. |
| `bool StringListInsertAt(string FileName, string KeyName, int index, String value)` | Inserts a string at a specific index. |
| `bool FormListInsertAt(string FileName, string KeyName, int index, Form value)` | Inserts a form reference at a specific index. |
| `bool IntListRemoveAt(string FileName, string KeyName, int index)` | Removes an item at a specific index from an integer list. |
| `bool FloatListRemoveAt(string FileName, string KeyName, int index)` | Removes an item at a specific index from a float list. |
| `bool StringListRemoveAt(string FileName, string KeyName, int index)` | Removes an item at a specific index from a string list. |
| `bool FormListRemoveAt(string FileName, string KeyName, int index)` | Removes an item at a specific index from a form list. |

### List Management

| Function | Description |
|----------|-------------|
| `int IntListClear(string FileName, string KeyName)` | Clears an integer list. |
| `int FloatListClear(string FileName, string KeyName)` | Clears a float list. |
| `int StringListClear(string FileName, string KeyName)` | Clears a string list. |
| `int FormListClear(string FileName, string KeyName)` | Clears a form reference list. |
| `int IntListCount(string FileName, string KeyName)` | Gets the size of an integer list. |
| `int FloatListCount(string FileName, string KeyName)` | Gets the size of a float list. |
| `int StringListCount(string FileName, string KeyName)` | Gets the size of a string list. |
| `int FormListCount(string FileName, string KeyName)` | Gets the size of a form reference list. |

### List Utilities

| Function | Description |
|----------|-------------|
| `int IntListCountValue(string FileName, string KeyName, int value, bool exclude = false)` | Counts occurrences of a value in an integer list. |
| `int FloatListCountValue(string FileName, string KeyName, float value, bool exclude = false)` | Counts occurrences of a value in a float list. |
| `int StringListCountValue(string FileName, string KeyName, String value, bool exclude = false)` | Counts occurrences of a value in a string list. |
| `int FormListCountValue(string FileName, string KeyName, Form value, bool exclude = false)` | Counts occurrences of a value in a form reference list. |
| `int IntListFind(string FileName, string KeyName, int value)` | Finds the index of a value in an integer list. |
| `int FloatListFind(string FileName, string KeyName, float value)` | Finds the index of a value in a float list. |
| `int StringListFind(string FileName, string KeyName, String value)` | Finds the index of a value in a string list. |
| `int FormListFind(string FileName, string KeyName, Form value)` | Finds the index of a value in a form reference list. |
| `bool IntListHas(string FileName, string KeyName, int value)` | Checks if a value exists in an integer list. |
| `bool FloatListHas(string FileName, string KeyName, float value)` | Checks if a value exists in a float list. |
| `bool StringListHas(string FileName, string KeyName, String value)` | Checks if a value exists in a string list. |
| `bool FormListHas(string FileName, string KeyName, Form value)` | Checks if a value exists in a form reference list. |

### List Arrays and Manipulation

| Function | Description |
|----------|-------------|
| `void IntListSlice(string FileName, string KeyName, int[] slice, int startIndex = 0)` | Copies a portion of an integer list into an array. |
| `void FloatListSlice(string FileName, string KeyName, float[] slice, int startIndex = 0)` | Copies a portion of a float list into an array. |
| `void StringListSlice(string FileName, string KeyName, string[] slice, int startIndex = 0)` | Copies a portion of a string list into an array. |
| `void FormListSlice(string FileName, string KeyName, Form[] slice, int startIndex = 0)` | Copies a portion of a form reference list into an array. |
| `int IntListResize(string FileName, string KeyName, int toLength, int filler = 0)` | Resizes an integer list. |
| `int FloatListResize(string FileName, string KeyName, int toLength, float filler = 0.0)` | Resizes a float list. |
| `int StringListResize(string FileName, string KeyName, int toLength, string filler = "")` | Resizes a string list. |
| `int FormListResize(string FileName, string KeyName, int toLength, Form filler = none)` | Resizes a form reference list. |
| `bool IntListCopy(string FileName, string KeyName, int[] copy)` | Copies an integer list to an array. |
| `bool FloatListCopy(string FileName, string KeyName, float[] copy)` | Copies a float list to an array. |
| `bool StringListCopy(string FileName, string KeyName, string[] copy)` | Copies a string list to an array. |
| `bool FormListCopy(string FileName, string KeyName, Form[] copy)` | Copies a form reference list to an array. |
| `int[] IntListToArray(string FileName, string KeyName)` | Creates a new array from an integer list. |
| `float[] FloatListToArray(string FileName, string KeyName)` | Creates a new array from a float list. |
| `string[] StringListToArray(string FileName, string KeyName)` | Creates a new array from a string list. |
| `Form[] FormListToArray(string FileName, string KeyName)` | Creates a new array from a form reference list. |
| `Int IntListAdjust(string FileName, string KeyName, int index, Int amount)` | Adjusts a value in an integer list. |
| `float FloatListAdjust(string FileName, string KeyName, int index, float amount)` | Adjusts a value in a float list. |
| `int IntListRandom(string FileName, string KeyName)` | Gets a random value from an integer list. |
| `float FloatListRandom(string FileName, string KeyName)` | Gets a random value from a float list. |
| `string StringListRandom(string FileName, string KeyName)` | Gets a random value from a string list. |
| `Form FormListRandom(string FileName, string KeyName)` | Gets a random value from a form reference list. |

## Prefix Operations

| Function | Description |
|----------|-------------|
| `int CountIntValuePrefix(string FileName, string PrefixKey)` | Counts integer values with the specified prefix. |
| `int CountFloatValuePrefix(string FileName, string PrefixKey)` | Counts float values with the specified prefix. |
| `int CountStringValuePrefix(string FileName, string PrefixKey)` | Counts string values with the specified prefix. |
| `int CountFormValuePrefix(string FileName, string PrefixKey)` | Counts form reference values with the specified prefix. |
| `int CountIntListPrefix(string FileName, string PrefixKey)` | Counts integer lists with the specified prefix. |
| `int CountFloatListPrefix(string FileName, string PrefixKey)` | Counts float lists with the specified prefix. |
| `int CountStringListPrefix(string FileName, string PrefixKey)` | Counts string lists with the specified prefix. |
| `int CountFormListPrefix(string FileName, string PrefixKey)` | Counts form reference lists with the specified prefix. |
| `int CountAllPrefix(string FileName, string PrefixKey)` | Counts all values and lists with the specified prefix. |

## JSON Path Operations

### Setting Path Values

| Function | Description |
|----------|-------------|
| `void SetPathIntValue(string FileName, string Path, int value)` | Sets an integer at the specified JSON path. |
| `void SetPathFloatValue(string FileName, string Path, float value)` | Sets a float at the specified JSON path. |
| `void SetPathStringValue(string FileName, string Path, string value)` | Sets a string at the specified JSON path. |
| `void SetPathFormValue(string FileName, string Path, form value)` | Sets a form reference at the specified JSON path. |
| `bool SetRawPathValue(string FileName, string Path, string RawJSON)` | Sets a raw JSON value at the specified path. |

### Getting Path Values

| Function | Description |
|----------|-------------|
| `int GetPathIntValue(string FileName, string Path, int missing = 0)` | Gets an integer from the specified JSON path. |
| `float GetPathFloatValue(string FileName, string Path, float missing = 0.0)` | Gets a float from the specified JSON path. |
| `string GetPathStringValue(string FileName, string Path, string missing = "")` | Gets a string from the specified JSON path. |
| `form GetPathFormValue(string FileName, string Path, form missing = none)` | Gets a form reference from the specified JSON path. |
| `bool GetPathBoolValue(string FileName, string Path, bool missing = false)` | Gets a boolean from the specified JSON path. |

### Path Elements and Arrays

| Function | Description |
|----------|-------------|
| `int[] PathIntElements(string FileName, string Path, int invalidType = 0)` | Gets all integer elements at the path. |
| `float[] PathFloatElements(string FileName, string Path, float invalidType = 0.0)` | Gets all float elements at the path. |
| `string[] PathStringElements(string FileName, string Path, string invalidType = "")` | Gets all string elements at the path. |
| `form[] PathFormElements(string FileName, string Path, form invalidType = none)` | Gets all form reference elements at the path. |
| `int FindPathIntElement(string FileName, string Path, int toFind)` | Finds an integer element at the path. |
| `int FindPathFloatElement(string FileName, string Path, float toFind)` | Finds a float element at the path. |
| `int FindPathStringElement(string FileName, string Path, string toFind)` | Finds a string element at the path. |
| `int FindPathFormElement(string FileName, string Path, form toFind)` | Finds a form reference element at the path. |

### Path Information

| Function | Description |
|----------|-------------|
| `int PathCount(string FileName, string Path)` | Gets the count of elements at the path. |
| `string[] PathMembers(string FileName, string Path)` | Gets the member names at the path. |
| `bool CanResolvePath(string FileName, string Path)` | Checks if the path exists. |
| `bool IsPathString(string FileName, string Path)` | Checks if the path points to a string. |
| `bool IsPathNumber(string FileName, string Path)` | Checks if the path points to a number. |
| `bool IsPathForm(string FileName, string Path)` | Checks if the path points to a form reference. |
| `bool IsPathBool(string FileName, string Path)` | Checks if the path points to a boolean. |
| `bool IsPathArray(string FileName, string Path)` | Checks if the path points to an array. |
| `bool IsPathObject(string FileName, string Path)` | Checks if the path points to an object. |

### Path Array Operations

| Function | Description |
|----------|-------------|
| `void SetPathIntArray(string FileName, string Path, int[] arr, bool append = false)` | Sets an integer array at the path. |
| `void SetPathFloatArray(string FileName, string Path, float[] arr, bool append = false)` | Sets a float array at the path. |
| `void SetPathStringArray(string FileName, string Path, string[] arr, bool append = false)` | Sets a string array at the path. |
| `void SetPathFormArray(string FileName, string Path, form[] arr, bool append = false)` | Sets a form reference array at the path. |
| `void ClearPath(string FileName, string Path)` | Clears the value at the path. |
| `void ClearPathIndex(string FileName, string Path, int Index)` | Clears a specific index at the path. |

### Debug Function

| Function | Description |
|----------|-------------|
| `void ClearAll(string FileName)` | Clears all data in the file (for debugging). |

## Usage Notes

1. Files are saved/loaded in JSON format in this directory: `data/skse/plugins/StorageUtilData/`
2. You can specify folder paths: `"../MyData/config"` saves to `data/skse/plugins/MyData/config.json`
3. The `.json` extension is automatically added if not provided
4. Manual calls to `Load()` or `Save()` are usually unnecessary
5. Modified files are automatically saved when the player saves their game
6. Unsaved changes are discarded when loading a save if not previously saved

## JSON Path Syntax Examples

To access nested JSON data, use path syntax:

```json
{
  "foo": {
    "bar": [3, 10, 7]
  }
}
```

To get the value `10` from the above JSON:
```
GetPathIntValue("filename.json", ".foo.bar[1]")
```
