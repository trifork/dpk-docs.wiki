## Templates
Three files are associated with a PDF template:
* <template_identifier>.pdf
* <template_identifier>_layout.json
* <template_identifier>_config.text


### PDF file

### Layout file

### Configuration file




[dpk-flux](https://github.com/trifork/dpk-flux/tree/main)/[deploy](https://github.com/trifork/dpk-flux/tree/main/deploy)/[test](https://github.com/trifork/dpk-flux/tree/main/deploy/test)/[pdf-service](https://github.com/trifork/dpk-flux/tree/main/deploy/test/pdf-service)
/templates/


PDF _**templates**_ are stored in the database as Base 64 encoded strings. 
Each template has an associated _**configuration**_ file and optionally an _**attachment**_ document.

PDF attachments are stored as Base64 encoded strings, while configurations are stored in a JSON format.


## 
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


### PDF configuration
A JSON configuration object consist of properties stating the date format to be used in the letters as well as a list of text elements to be added to the letters.
```
String dateFormat
PdfElement[] elements
```
Each text element of the a letter has the following properties to define styling, placement and content:

```
String key                          // Naming of the text element, e.g. "name", "date", "greeting" 
DetailType type,                    // Enum type of text element: Text, date or link
String text,                        // Text with placeholder values to be printed in the letter, e.g. "Kære $firstName$ $lastName$
String alternativeText,             // Alternative text for hyper links. Only used for text elements of type "Link"
String font,                        // Font name which must exist in iText Font Factory. See section about fonts
float fontSize,                     // Font size
FontColor fontColor,                // RGP font color, e.g. "fontColor":{"red":100,"green":200,"blue":0}
String fontStyle,                   // Font style [NORMAL, BOLD, ITALIC, BOLDITALIC]
String alignment,                   // Text alignment [LEFT, RIGHT, CENTER, JUSTIFIED]
int lineSpacing,                    // Line spacing                  
PdfElementBounds position           // Position of element
```
The position of a text element is defined by four coordinates in PdfElementBounds of a text column:
```
int left,              // The x-coordinate of the left edge of the column
int bottom,            // The y-coordinate of the bottom edge of the column
int right,             // The x-coordinate of the right edge of the column
int top                // The y-coordinate of the top edge of the column
```
An A4 page has a page height of  **842** and a page width of **595**.

### Placeholder values
Placeholder values linked to a template are stored in the template table within the database as a comma-separated list. These placeholder values need to align with the expected values of the request from NSP. Additionally, requesters are responsible for ensuring compliance with the configurations associated with the requested templates.


Placeholder values within a text is indicated using dollar signs, e.g. 

```
"Min adresse er: $RecipientAddress$, $RecipientCity$ $RecipientPostalCode$"
```

Placeholders for fixed recipient values _identifier, identifier source, first name, last name, address, city and postal code_ must be written in **PascalCase** and must have **Recipient prefix**, e.g. RecipientIdentifier, RecipientIdentifierSource, RecipientFirstName, RecipientLastName, RecipientAddress, RecipientCity and RecipientPostalCode. 


Placeholder _date_ holds timestamp of pdf rendering/dispatch date.

### Fonts 
iText has a limited amount of preregistered fonts. iText have the following fonts preregistered [times-italic, helvetica-bold, courier-boldoblique, helvetica-boldoblique, helvetica, courier-bold, courier-oblique, zapfdingbats, times-roman, symbol, helvetica-oblique, times-bold, courier, times-bolditalic]. [calibri, corbel] are imported during runtime by request from the customer at the moment.

Fonts are imported as ttf-files from the ressource folder.

### Configuration file example
```
{
  "dateFormat":"d. MMMMM yyyy",
  "elements":[
    {
      "key":"address",
      "type":"TEXT",
      "text":"$RecipientAddress$\n$RecipientCity$ $RecipientPostalCode$",
      "alternativeText":null,
      "fontSize":10,
      "font":"Corbel",
      "fontStyle":"NORMAL",
      "fontColor":{
        "red":0,
        "green":0,
        "blue":0
      },
      "lineSpacing":3,
      "alignment":"LEFT",
      "position":{
        "left":71,
        "bottom":695,
        "right":541,
        "top":200
      }
    },
    {
      "key":"greeting",
      "type":"TEXT",
      "text":"Kære $RecipientFirstName$ $RecipientLastName$",
      "alternativeText":null,
      "fontSize":11,
      "font":"calibri-regular",
      "fontStyle":"NORMAL",
      "fontColor":{
        "red":0,
        "green":0,
        "blue":0
      },
      "lineSpacing":3,
      "alignment":"LEFT",
      "position":{
        "left":71,
        "bottom":568,
        "right":541,
        "top":200
      }
    },
    {
      "key":"date",
      "type":"DATE",
      "text":"$date$",
      "alternativeText":null,
      "fontSize":10,
      "font":"Corbel",
      "fontStyle":"NORMAL",
      "fontColor":{
        "red":0,
        "green":0,
        "blue":0
      },
      "lineSpacing":3,
      "alignment":"LEFT",
      "position":{
        "left":71,
        "bottom":745,
        "right":541,
        "top":200
      }
    },
    {
      "key":"linkTilSundhedDk",
      "type":"LINK",
      "text":"Læs, hvordan du gør, på $linkTilSundhedDk$",
      "alternativeText":"sundhed.dk",
      "fontSize":11,
      "font":"calibri-regular",
      "fontStyle":"NORMAL",
      "fontColor":{
        "red":0,
        "green":0,
        "blue":0
      },
      "lineSpacing":3,
      "alignment":"LEFT",
      "position":{
        "left":71,
        "bottom":317,
        "right":538,
        "top":200
      }
    }
  ]
}
```