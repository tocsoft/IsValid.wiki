You can validate ISBN numbers for eather version 10 or 13
```c#
bool isValidISBN = "0596004427".IsValid().Isbn(); 
```
or by validating them as one other the other
```c#
bool isValidISBN = "0596004427".IsValid().Isbn(IsbnVersion.Ten); 
bool isValidISBN  = "978-3-8362-2119-1".IsValid().Isbn(IsbnVersion.Thirteen); 
```