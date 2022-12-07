Welcome to the JSONExtensionPublic wiki!

# Types
Supported types:
* Null
* Bool
* Integer
* Integer64
* Float
* Double
* Vector
* String
* JSON object
* JSON array
* UObject(passing as pointer)

# Setters
For JSON object Set&lt;type>, SetObjectPointer, Append&lt;type>  
For JSON array Add&lt;type>, AddObjectPointer, Append&lt;type>ToArray  

# Getters
For JSON object Get&lt;type>, GetObjectPointer  
For JSON array Get&lt;type>FromArray, GetObjectPointerFromArray  

# C++
## Setup
In your Game.build.cs add following  
```PublicDependencyModuleNames.Add("JSONExtension");```  
After this step you will need to ```Generate Visual Studio project files```  
![image](https://user-images.githubusercontent.com/40473939/205985858-a8aaada9-b0a8-4d76-ac64-967307e1e370.png)

## Include
```JSONData.h``` contains ```FJSONData``` and ```FJSONDataArray```

# Example
```json
{
    "someString": "Some text here",
    "someBool": true,
    "someVector": [12.5, 14.7, 99.3],
    "someArray": [
        null,
        15,
        "text",
        {
            "key": "value",
            "someInteger": 150
        }
    ],
    "object": {
        "key": "Another value",
        "anotherInteger": 42
    }
}
```

## Blueprints
![image](https://user-images.githubusercontent.com/40473939/206202841-45fec29a-1f7e-4431-925d-f8f71c29f1a1.png)


## C++
```C++
#include "JSONData.h"

FJSONData example()
{
    return FJSONData().setString("someString", "Some text here").setBool("someBool", true).setVector("someVector", { 12.5, 14.7, 99.3 }).
        setArray
        (
            "someArray",
            FJSONArrayData().addNull().addInteger(15).addString("text").addObject(FJSONData().setString("key", "value").setInteger("someInteger", 150))
        ).setObject("object", FJSONData().setString("key", "Another value").setInteger("anotherInteger", 42));
}
```


