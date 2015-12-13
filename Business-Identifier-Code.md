You can validate BIC/Swift codes.
```c#
bool isValidBIC = "AAAAGBA5".IsValid().BusinessIdentifierCode(); 
```
or with the optional branch code
```c#
bool isValidBIC = "AAAAGBA5045".IsValid().BusinessIdentifierCode(); 
```