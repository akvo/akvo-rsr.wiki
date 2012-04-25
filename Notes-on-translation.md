When tagging for translation there are some things that will make life a lot easier for translators. 

Avoid " within a string marked for translation. Use ' where ever possible instead since " is escaped to \" in the .po file.

Keep text in {% blocktrans %} on one line, including the blocktrans tag itself. This is because otherwise all the whitespace is included in the translation text.

Use dicts for string interpolation.

As little HTML in a blocktrans as possible. Some HTML can't be avoided though.

For translators: If the referenced document is a .html file or it's obvious that the text is used in a web context (tags in the text is a giveaway) all extra whitespace can be ignored, particularly \n (newline) and \t (tab) characters that may appear in certain cases. However in  a few cases, e.g. email templates formatting of this type may be relevant.