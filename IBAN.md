You can validate IBANs for many counties. ISO 13616:2007
```c#
bool isValidIBAN = "GB19 LOYD 3096 1700 7099 43".IsValid().Iban(); 
```
*Note:* for countries we support validating back accounts we also validate the extacted details against that counties bank account.