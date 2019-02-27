**Exceptions, happened in [Image.Gdal](https://github.com/Gigas002/GTiff2Tiles/wiki/Image.Gdal) class.**

**Inherits from `System.Exception`.**

- [Namespace](#namespace)
- [Constructors](#constructors)

# Namespace
[GTiff2Tiles.Core.Exceptions.Image](https://github.com/Gigas002/GTiff2Tiles/wiki/Exceptions.Image)

# Constructors

**Description:**
Creates new object with passed error message.

**Syntax:**
```c#
public GdalException(string errorMessage) : base(errorMessage)
```

**Parameters:**

|     Type      |     Name     |  Description  |
| :-----------: | :----------: | :-----------: |
| System.String | errorMessage | Error message |


**Description:**
Creates new object with passed error message and a reference to the inner exception that is the cause of this exception.

**Syntax:**
```c#
public GdalException(string errorMessage, Exception innerException) : base(errorMessage, innerException)
```

**Parameters:**

|       Type       |      Name      |   Description   |
| :--------------: | :------------: | :-------------: |
|  System.String   |  errorMessage  |  Error message  |
| System.Exception | innerException | Inner exception |

