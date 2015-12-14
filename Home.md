To activate all you have to do is add `` Using IsValid; ``
to your using statements at the top of each page then call one of the below tests

For locale specific validations locales can be passed into the the cal lto ```IsValid```

```c#

var val = "".IsValid("en-GB");

```

The current things IsValid can validate against are:
- string 
 - [Credit card numbers](Credit-Card-Numbers)
 - [Email addresses](Email-Addresses)
 - [IP Addresses](IP-Addresses)
 - [Lowercase](Lowercase)
 - [Uppercase](Uppercase)
 - [Mobile Phone numbers](Mobile-Phone-Numbers)
 - [Numeric](Numerics)
 - [ISBN](ISBN)
 - [Bank Accounts](Bank-Accounts)
 - [IBAN - International Bank Account Number - ISO 13616:2007](IBAN)
 - [Business Identifier Code - BIC/Swift code - ISO 9362](Business-Identifier-Code)
- objects
 - [Model](Data-Annotations)