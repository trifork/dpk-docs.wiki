PDF templates are stored in the database as Base 64 encoded strings. 
Each template has an associated configuration file and optionally an attachment document.

PDF attachments are stored as Base 64 encoded strings, while configurations are stored in a JSON format.

### PDF configuration
A JSON configuration file consist of properties stating the date format to be used in the letters as well as a list of text elements to be added to the letters.
```
String dateFormat
PdfElement[] elements
```
Each text elements

```
String key                          // Naming of the text element, e.g. "name", "date", "greeting" 
DetailType type,                    // Enum type of text element: Text, date or link
String text,                        // Text with placeholder values to be printed in the letter, e.g. "Kære $firstName$ $lastName$
String alternativeText,             // Alternative text for hyper links. Only used for text elements of type "Link"
String font,                        // Font name which must exist in iText Font Factory. iText have the following fonts preregistered [times-italic, helvetica-bold, courier-boldoblique, helvetica-boldoblique, helvetica, courier-bold, courier-oblique, zapfdingbats, times-roman, symbol, helvetica-oblique, times-bold, courier, times-bolditalic]. [calibri, corbel] are imported during runtime.
float fontSize,                     // Font size
FontColor fontColor,                // RGP font color, e.g. "fontColor":{"red":100,"green":200,"blue":0}
String fontStyle,                   // Font style [NORMAL, BOLD, ITALIC, BOLDITALIC]
String alignment,                   // Text alignment [LEFT, RIGHT, CENTER, JUSTIFIED]
int lineSpacing,                    // Line spacing                  
PdfElementBounds position           // Position of element
```

### Placeholder values
Placeholder value are stored in the template table in the database as a comma seperated list
All placeholder values must match with expected values of the request from NSP and vice versa