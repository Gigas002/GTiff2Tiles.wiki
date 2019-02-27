**Static class with Gdal constants.**

- [Namespace](#namespace)
- [Constants](#constants)
  * [Proj4](#proj4)
  * [GdalInfo](#gdalinfo)
  * [GdalWarp](#gdalwarp)

# Namespace
[GTiff2Tiles.Core.Enums.Image](https://github.com/Gigas002/GTiff2Tiles/wiki/Enums.Image)

# Constants

## Proj4

|     Type      |  Name   |     Value     |
| :-----------: | :-----: | :-----------: |
| System.String | LongLat | +proj=longlat |
| System.String |  Wgs84  | +datum=WGS84  |

## GdalInfo

|     Type      | Name  | Value |
| :-----------: | :---: | :---: |
| System.String | Block | Block |
| System.String | Byte  | Byte  |

## GdalWarp

|      Type       |       Name       |                            Value                             |
| :-------------: | :--------------: | :----------------------------------------------------------: |
| System.String[] | RepairTifOptions | "-overwrite", "-t_srs", "EPSG:4326", "-co", "TILED=YES", "-multi", "-srcnodata", "0", "-nosrcalpha", "-dstalpha", "0" |
|  System.String  |   TempFileName   |                             Temp                             |
