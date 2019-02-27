**Class with static methods for check the errors.**

- [Namespace](#namespace)
- [Methods](#methods)
  * [CheckInputFile](#checkinputfile)
  * [CheckOutputDirectory](#checkoutputdirectory)

# Namespace
[GTiff2Tiles.Core.Helpers](https://github.com/Gigas002/GTiff2Tiles/wiki/Helpers)

# Methods

## CheckInputFile

**Description:**
Checks the existance, projection, block and byte.

**Syntax:**
```c#
public static bool CheckInputFile(FileInfo inputFileInfo)
```

**Parameters:**

|                   Type                   |      Name      |                  Description                  |
| :--------------------------------------: | :------------: | :-------------------------------------------: |
|            System.IO.FileInfo            | inputFileInfo  |                  Input file                   |

**Returns:**
`System.Boolean`, `True` if no errors in input file, `False` otherwise

## CheckOutputDirectory

**Description:**
Checks, if can create the output directory and it's empty.

**Syntax:**
```c#
public static void CheckOutputDirectory(DirectoryInfo outputDirectoryInfo)
```

**Parameters:**

|          Type           |        Name         |   Description    |
| :---------------------: | :-----------------: | :--------------: |
| System.IO.DirectoryInfo | outputDirectoryInfo | Output directory |
