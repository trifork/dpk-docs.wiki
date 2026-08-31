### New templates
Templates should be sent to Jakob Østergaard Rasmussen (jora@trifork.com).
Templates should be provided in `DOCX`, `ODT` or similar formats, if they include textual examples such as names, addresses, links, and text intended for replacement with recipient-specific information. Alternatively, templates can be in `PDF` format, if they do not include text that requires later replacement with recipient-specific data. If sending a PDF with intended dynamic data, please remove lines with dynamic data from the PDF and send that along with an example PDF of the desired result.

Edible formats like DOCX and ODT are preferred.

It can take up to a day for us to prepare a template - based on how complex the template is.

It is possible to update existing templates (besides creating a new one with a new identifier). It may take up to 30 minutes before the updated version is used after deployment.

### Template identifiers
A PDF template is uniquely identified by a string identifier, which is used in HTTP POST requests to specify the exact templates for physical and digital letters, denoted by the keys `template_digital` and `template_physical`.

The `template_digital` key may not be empty, while `template_physical` can be omitted if physical post is not desired.

A template must be configured to support physical post, since it needs additional configuration for sending to Strålfors.

#### Existing Templates

__Prod__
| Identifier                                                                  | Mandatory Substitution Values                                                                         | Optional Substitution Values |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|------------------------------|
| fgvhr/20241218/digital/BekraeftelseRegistreringFravalg                      | - `ikrafttraedelsesdato`                                                                              | - `date`                     |
| fgvhr/20241218/physical/BekraeftelseRegistreringFravalg                     | - `ikrafttraedelsesdato`                                                                              | - `date`                     |
| fgvhr/20241218/digital/BekraeftelseFortrydelseFravalg                       |                                                                                                       | - `date`                     |
| fgvhr/20241218/physical/BekraeftelseFortrydelseFravalg                      |                                                                                                       | - `date`                     |
| fgvhr/20241218/digital/PaamindelseRegistreringFravalg                       |                                                                                                       | - `date`                     |
| fgvhr/20241218/physical/PaamindelseRegistreringFravalg                      |                                                                                                       | - `date`                     |
 [ODR/20250911/digital/18aarHarTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_18_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| [ODR/20250911/digital/18aarIkkeTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_18_ikke_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| [ODR/20250911/digital/IndrejstHarTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_indrejst_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| [ODR/20250911/digital/IndrejstIkkeTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_indrejst_ikke_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/18aarHarTagetStilling                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/18aarIkkeTagetStilling                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/IndrejstHarTagetStilling                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/IndrejstIkkeTagetStilling                      |                                                                                                       | - `date`             |
| DLTG/20250523/digital/Graviditetsoplysninger                      | - `NyesteTermin`                                                                                                      |                     |
| DLTG/20250523/physical/Graviditetsoplysninger                      | - `NyesteTermin`                                                                                                       |                     |
| DDTV/20250910/digital/informationsbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/digital/paamindelsesbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/digital/bekraeftelsesbrev                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/digital/afvisningsbrev_t1                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/digital/afvisningsbrev_t2                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/digital/afvisningsbrev_t3                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/informationsbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/physical/paamindelsesbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/physical/bekraeftelsesbrev                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/afvisningsbrev_t1                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/afvisningsbrev_t2                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/afvisningsbrev_t3                      | - `organisation`                                                                                                      | - `date`                     |

__Test__
| Identifier                                                                  | Mandatory Substitution Values                                                                         | Optional Substitution Values |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|------------------------------|
| fgvhr/20241218/digital/BekraeftelseRegistreringFravalg                      | - `ikrafttraedelsesdato`                                                                              | - `date`                     |
| fgvhr/20241218/physical/BekraeftelseRegistreringFravalg                     | - `ikrafttraedelsesdato`                                                                              | - `date`                     |
| fgvhr/20241218/digital/BekraeftelseFortrydelseFravalg                       |                                                                                                       | - `date`                     |
| fgvhr/20241218/physical/BekraeftelseFortrydelseFravalg                      |                                                                                                       | - `date`                     |
| fgvhr/20241218/digital/PaamindelseRegistreringFravalg                       |                                                                                                       | - `date`                     |
| fgvhr/20241218/physical/PaamindelseRegistreringFravalg                      |                                                                                                       | - `date`                     |
| fgvhr/20260507/digital/PaamindelseRegistreringFravalg                       | - `registreringsdato`                                                                                                      | - `date`                     |
| fgvhr/20260507/physical/PaamindelseRegistreringFravalg                      | - `registreringsdato`                                                                                                      | - `date`                     |
| DLTG/20250523/digital/Graviditetsoplysninger                      | - `NyesteTermin`                                                                                                      |                     |
| DLTG/20250523/physical/Graviditetsoplysninger                      | - `NyesteTermin`                                                                                                       |                     |
| SDS-DPA-Sandbox-skabelon                      | - `flettefelt1`<br>   - `flettefelt2`<br> - `flettefelt3`                                                                                                    | - `date`                     |
| DDTV/20250910/digital/informationsbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/digital/paamindelsesbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/digital/bekraeftelsesbrev                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/digital/afvisningsbrev_t1                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/digital/afvisningsbrev_t2                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/digital/afvisningsbrev_t3                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/informationsbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/physical/paamindelsesbrev                      |                                                                                                       | - `date`                     |
| DDTV/20250910/physical/bekraeftelsesbrev                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/afvisningsbrev_t1                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/afvisningsbrev_t2                      | - `organisation`                                                                                                      | - `date`                     |
| DDTV/20250910/physical/afvisningsbrev_t3                      | - `organisation`                                                                                                      | - `date`                     |
| [ODR/20250911/digital/18aarHarTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_18_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| [ODR/20250911/digital/18aarIkkeTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_18_ikke_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| [ODR/20250911/digital/IndrejstHarTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_indrejst_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| [ODR/20250911/digital/IndrejstIkkeTagetStilling](https://github.com/trifork/dpk-docs/blob/main/templates/ODR/odr_indrejst_ikke_taget_stilling_digital.pdf)                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/18aarHarTagetStilling                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/18aarIkkeTagetStilling                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/IndrejstHarTagetStilling                      |                                                                                                       | - `date`             |
| ODR/20250911/physical/IndrejstIkkeTagetStilling                      |                                                                                                       | - `date`             |

A description of (generic) optional substitution values:

* `date`: This will override the date specified in the top-left/right side of the letter. If no `date` is provided, the PDF service will use the current date at the time of PDF generation. Giving this value in a template that does not expect it _will not_ give a validation error but will not be inserted in the letter.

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

Currently, four additional fonts have been added to support the fonts utilized in the provided templates:
* calibri
* corbel
* segoe-ui
* segoe-ui-black

Utilizing fonts not listed above will require additional configuration effort for templates compared to using fonts that are already registered. This will be reflected in the amount of hours spent configuring new templates.




















