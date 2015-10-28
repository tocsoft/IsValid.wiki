Will validate based on a supported locale.
```c#
bool isValid = "07700956823".IsValid("en-GB").MobilePhone(); 
bool isValid = "07700956823".IsValid().MobilePhone();  // defaults to CurrentUICulture 
```

**Supported locales are:**

* zh-CN
* zh-TW
* en-ZA
* en-AU
* fr-FR
* en-HK
* pt-PT
* el-GR
* en-GB
* en-US
* en-ZM
* ru-RU
* nb-NO
* nn-NO
