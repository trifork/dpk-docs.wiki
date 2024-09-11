### New templates
Templates must be sent to Dikte Straadt (dist@trifork.com) or Jakob Østergaard Rasmussen (jora@trifork.com).
Templates should be provided in `DOCX`, `ODT` or similar formats, if they include textual examples such as names, addresses, links, and text intended for replacement with recipient-specific information. Alternatively, templates can be in `PDF` format, if they do not include text that requires later replacement with recipient-specific data. Edible formats like DOCX and ODT are preferred.

### Template identifiers
A PDF template is uniquely identified by a string identifier, which is used in HTTP POST requests to specify the exact templates for physical and digital letters, denoted by the keys `template_digital` and `template_physical`.

#### Existing Templates
Currently, there are six valid templates:

* `BekraeftelseRegistrering_digital` (Bekræftelse af registrering af fravalg for breve til Digital Post):

   Has the following valid substitution values:
   * `linkTilSundhedDk1`: Hyperlink to reverse the decision.
   * `linkTilSundhedDk2`: Hyperlink to a page with additional information.
   * `ikrafttraedelsesdato`: The date from which the decision will become legally binding and operative.
* `BekraeftelseRegistrering_fysisk` (Bekræftelse af registrering af fravalg for breve til Strålfors).

   Has the following valid substitution values:
   * `linkTilSundhedDk1`: Hyperlink to reverse the decision.
   * `linkTilSundhedDk2`: Hyperlink to a page with additional information.
   * `ikrafttraedelsesdato`: The date from which the decision will become legally binding and operative.
* `BekraeftelseFortrydelse_digital` (Bekræftelse af registering af fortrydelse af fravalg til Digital Post)

   Has the following valid substitution values:
   * `linkTilSundhedDk`: Hyperlink to a page with additional information.
* `BekraeftelseFortrydelse_fysisk` (Bekræftelse af registering af fortrydelse af fravalg til Strålfors)

   Has the following valid substitution values:
   * `linkTilSundhedDk`: Hyperlink to a page with additional information.
* `Paamindelse_digital` (Påmindelse om registreret fravalg til Digital Post)

   Has the following valid substitution values:
   * `linkTilSundhedDk`: Hyperlink to a page with additional information.
* `Paamindelse_fysisk` (Påmindelse om registreret fravalg til Strålfors)

   Has the following valid substitution values:
   * `linkTilSundhedDk`: Hyperlink to a page with additional information.

The templates `BekraeftelseRegistrering_digital`, `BekraeftelseRegistrering_fysisk`, `BekraeftelseFortrydelse_digital`, `BekraeftelseFortrydelse_fysisk`, `Paamindelse_digital` og `Paamindelse_fysisk` all accept an additional `date` substitution value which will override the date specified in the top-left side of the letter. If no `date` is provided, the PDF service will use the current date at the time of PDF generation.

### Strålfors letter limitations
You can upload PDF files to SConnect Brevtester (https://brevtest.sconnect.dk/) to verify the template layout. It's important to keep the upper-left section of a Strålfors letter free of any text, as this text won't appear in the printed letter. See figure below. In this instance, the date will be omitted from the printed letter by Strålfors.

![image](https://github.com/trifork/dpk-docs/assets/142223698/ccb99a6e-1d70-48c5-8eed-6d65e65a5dc5)
 
### Fonts
The iText library, which is employed for rendering PDF files, comes with a predefined set of fonts. The following fonts are included with iText:
* times-roman, times-italic, times-bold, times-bolditalic
* helvetica, helvetica-bold, helvetica-boldoblique, helvetica-oblique
* courier, courier-boldoblique, courier-bold, courier-oblique
* zapfdingbats
* symbol 

Currently, two additional fonts have been added to support the fonts utilized in the provided templates:
* calibri
* corbel

Utilizing fonts not listed above will require additional configuration effort for templates compared to using fonts that are already registered. This will be reflected in the amount of hours spent configuring new templates.




















