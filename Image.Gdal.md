**Gdal's method to work with input files.**

- [Namespace](#namespace)
- [Methods](#methods)
  * [Warp](#warp)
  * [Info](#info)

# Namespace
[GTiff2Tiles.Core.Image](https://github.com/Gigas002/GTiff2Tiles/wiki/Image)

# Methods

## Warp
**Description:**
Runs GdalWarp with passed parameters.

**Syntax:**
```c#
public static void Warp(FileInfo inputFileInfo, FileInfo outputFileInfo, string[] options, OSGeo.GDAL.Gdal.GDALProgressFuncDelegate callback = null)
```

**Parameters:**

|                   Type                   |      Name      |                  Description                  |
| :--------------------------------------: | :------------: | :-------------------------------------------: |
|            System.IO.FileInfo            | inputFileInfo  |                  Input file                   |
|            System.IO.FileInfo            | outputFileInfo |                  Output file                  |
|             System.String[]              |    options     |       Array of System.String parameters       |
| OSGeo.GDAL.Gdal.GDALProgressFuncDelegate |    callback    | Delegate for for progress reporting from Gdal |

**Throws:**

- [GTiff2Tiles.Core.Exceptions.Image.GdalException](https://github.com/Gigas002/GTiff2Tiles/wiki/Exceptions.Image.GdalException)

## Info
**Description:**
Runs GdalInfo with passed parameters.

**Syntax:**
```c#
public static string Info(FileInfo inputFileInfo, string[] options = null)
```

**Parameters:**

|        Type        |     Name      |            Description            |
| :----------------: | :-----------: | :-------------------------------: |
| System.IO.FileInfo | inputFileInfo |            Input file             |
|  System.String[]   |    options    | Array of System.String parameters |

**Returns:**
`System.String` from GdalInfo.

**Throws:**

- [GTiff2Tiles.Core.Exceptions.Image.GdalException](https://github.com/Gigas002/GTiff2Tiles/wiki/Exceptions.Image.GdalException)