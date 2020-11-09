<img align="right" src="https://codecombat.com/images/pages/contribute/tile_diplomat.png" />

Hello [Diplomats](https://codecombat.com/contribute/diplomat)! Welcome to the developer wiki for CodeCombat. These documents are designed to give you everything you need to know, technical and non-technical, to dive into the project. If you see an opportunity to improve the docs, go ahead!

### Index:
* [Meaning of i18n](#meaning-of-i18n)
* [Translating](#translating)
 * [The static content](#the-static-content)
 * [The dynamic content](#the-dynamic-content)
* [Useful Links](#useful-links)
* [Language-Specific Translation Guides](#translation-guides)

### Meaning of i18n
Internationalization (sometimes shortened to "I18N, meaning "I - eighteen letters - N") is the process of planning and implementing products and services so that they can easily be adapted to specific local languages and cultures, a process called localization (sometimes shortened to "l10n", meaning "l - ten letters - n"); this last is the process of adapting a product or service to a particular language, culture, and desired local "look-and-feel".

### Translating:
#### The static content
The website's i18n is done by editing locale files in [app/locale](https://github.com/codecombat/codecombat/tree/master/app/locale).

![GitHub translation example](https://www.dropbox.com/s/4ad3w1b2k51z2de/diplomat-wiki-github-example.png?raw=1)

If you can't figure out how it is done, just follow this simple procedure:

1. Fork the [CodeCombat repository](https://github.com/codecombat/codecombat).
1. Look at [app/locale/locale.coffee](https://github.com/codecombat/codecombat/blob/master/app/locale/locale.coffee) to find the language code you want to translate into, like ["fr"](https://github.com/codecombat/codecombat/blob/master/app/locale/locale.coffee#L23).
1. Open the file in app/locale, like ["fr.coffee"](https://github.com/codecombat/codecombat/blob/master/app/locale/fr.coffee).
1. Click edit, make your changes, and submit a pull request.
1. If you haven't already, sign the [Contributor License Agreement (CLA)](https://codecombat.com/cla).

##### Editing en.coffee

There is only one difference that you need to be aware of when editing en.coffee.  If you edit a line, you will have to append it with `# {change}` so that the translation manager realizes that you have made a change and can alert the diplomats so that they can transfer the change to other languages.

#### The dynamic content

To i18n the content of the game itself, just go to [i18n](http://direct.codecombat.com/i18n), choose your language, and start translating. For an example of how to translate in-game help articles, see [this forum thread](https://discourse.codecombat.com/t/how-to-translate-articles/11145).

![/i18n page example](https://www.dropbox.com/s/e2o023qn6sv58k0/diplomat-wiki-i18n-page.png?raw=1)

![/i18n page details](https://www.dropbox.com/s/24hlc6hst08iv8o/diplomat-wiki-i18n-details.png?raw=1)

#### Useful Links
* [codecombat.com/i18n database translation editor](http://direct.codecombat.com/i18n)
* [codecombat.com/contribute/diplomat info page](https://codecombat.com/contribute/diplomat)
* [GitHub locale files](https://github.com/codecombat/codecombat/tree/master/app/locale)

#### Language-Specific Translation Guides
* [Norsk Bokmål](https://github.com/codecombat/codecombat/wiki/i18n-Glossary-nb)
* [русский](https://github.com/codecombat/codecombat/wiki/i18n-Glossary-ru)
* [Spanish (Latin America)](https://github.com/codecombat/codecombat/wiki/i18n-Glossary-es-419)
* [українська](https://github.com/codecombat/codecombat/wiki/i18n-Glossary-uk)
* [Deutsch](https://github.com/codecombat/codecombat/wiki/i18n-Glossary-de)