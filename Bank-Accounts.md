You can validate Bank accounts numbers with branch codes/sort codes. 
```c#
bool isValidBankAccount = "00709943".IsValid("en-GB").BankAccount("30-96-17"); 
```
*note* country support is some what limited at the moment, if other countries are required let me know and provide me we a source for the validation algorithms, or pull requests welcome.
##Supported locales
- en-GB (UK domestic accounts)
