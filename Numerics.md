will validate strings that look like valid integers , doesn't use ``int.Parse``
```c#
bool isValid = "956823".IsValid().Numeric(); 
```