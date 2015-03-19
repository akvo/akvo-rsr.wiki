## Translations

We have 2 tranlsation options in RSR. One of them is an automatic translation service provided by Google Tranlsate using a Widget displayed on pages. The second is a manual translation of the user interface that is managed using Transifex and a team of translators.

### Google Translate Widget

~~You can turn this on and off via the Admin in the Partnersite settings.~~

This feature needs to be reactivated.

### Manual UI Translations

We have the option to change the language of the user interface into:

- English
- French
- Dutch
- German
- Spanish
- Russian

#### Update Process

The process to update the translations involves creating a .po file from the RSR system and uploading this into Transifex. From there the strings are available for our translators to check and enter the new strings in the local languages.

When we have new translations to be made we need to reach out to the translators to provide the new strings.

Once completed, we will need to collect the new files and load them back into RSR before the new information is available.

#### Translators

We have worked with a team of independent tranlsators to provide the current languages in RSR.

- English - native to RSR
- Dutch - Anke van Lenteren
- French - Isabelle Olivetti
- Spanish - Isabel Ordonez
- German - Sergio Atristain (Mars)
- Russian - Jura Khrapunov (UNDP)

#### Tooling
In order to get these translations collected, we use a system called [Transifex](https://www.transifex.com/) which has a good user interface for managing the tranlsations being done and for translators to use to enter the trnaslated content.

#### Process

- Add the tags to all strings within RSR that should be translated
- Generate the .po file from Django
- Upload the .po file into the Transifex interface
- Select the languages to be supported with the translations
- Assign translators to a language, assuring that every language is covered
- Translators perform the work and submit the translated strings into transifex
- Ensure all languages completed and approved
- Download the new .po files for each language
- Upload these into the RSR Codebase
- Run a Django script to distribute these strings to the templates

This process works the same way whether for RSR or for RSR Up - however for Up, we do not use .po files but an alternative Android format, the process otherwise remains the same.

Further technical information about implementing multilingual within RSR is available [here](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Features-Multilingual).