You can validate IP Addresses as either IPv4 and IPv6 with out caring which type 
```c#
bool isValidV4 = "127.0.0.1".IsValid().IPAddress(); 
bool isValidV6 = "2001:db8:0000:1:1:1:1:1".IsValid().IPAddress(); 
```
or by validating them as one other the other
```c#
bool isValidV4 = "127.0.0.1".IsValid().IPAddressV4(); 
bool isValidV6 = "2001:db8:0000:1:1:1:1:1".IsValid().IPAddressV4(); 
```
or its event possible to validate the addresses as other address families
```c#
bool isValidIP = "127.0.0.1".IsValid().IPAddress(AddressFamily.InterNetwork);
```