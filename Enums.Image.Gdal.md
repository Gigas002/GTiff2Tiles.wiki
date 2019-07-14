**Static class with Gdal constants.**

- [Namespace](#namespace)
- [Constants](#constants)
  - [Proj4](#proj4)
  - [GdalInfo](#gdalinfo)
  - [GdalWarp](#gdalwarp)

# Namespace
[GTiff2Tiles.Core.Enums.Image](https://github.com/Gigas002/GTiff2Tiles/wiki/Enums.Image)

# Constants

## Proj4

|     Type      |  Name   |     Value     |
| :-----------: | :-----: | :-----------: |
| System.String | LongLat | +proj=longlat |
| System.String |  Wgs84  | +datum=WGS84  |

## GdalInfo

|     Type      | Name |   Value   |
| :-----------: | :--: | :-------: |
| System.String | Byte | Type=Byte |

## GdalWarp

|      Type       |       Name       |                            Value                             |
| :-------------: | :--------------: | :----------------------------------------------------------: |
| System.String[] | RepairTifOptions | "-overwrite", "-t_srs", "EPSG:4326", "-multi", "-srcnodata", "0", "-of", "GTiff", "-ot", "Byte" |
|  System.String  |   TempFileName   |                             Temp                             |