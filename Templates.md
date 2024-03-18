### Templates
Templates must be uploaded to _**XXXX**_ and stored in the database.

A PDF template is uniquely identified by a string identifier, which is used in HTTP POST requests to specify the exact templates to use for physical and digital letter, for example:
* Bekraeftelse_digital
* Bekraeftelse_fysisk
* Paamindelse_digital
* Paamindelse_fysisk
* ...

For each uploaded template, a suffix is appended to the template name to indicate its version.

The naming convention for templates is as follows:

```
<template_identifier>_<template_version>.pdf
```

### Examples of uploaded PDF templates
* Bekraeftelse_digital_1.pdf
* Bekraeftelse_digital_2.pdf
* Bekraeftelse_fysisk_1.pdf
* Bekraeftelse_fysisk_2.pdf
* Paamindelse_digital_1.pdf
* Paamindelse_digital_2.pdf
* Paamindelse_digital_3.pdf
* Paamindelse_fysisk_1.pdf
* ...
