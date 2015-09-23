Please Help!
------------

SyncTrayzor is fully internationalized, and is now looking for translators willing to give up an hour (or less) of their time to provide translations.

Translation is hosted by [Transifex](https://www.transifex.com). Please [visit the SyncTrayzor project](https://www.transifex.com/projects/p/synctrayzor/), and start contributing to your language.

New languages have to be approved by a maintainer, but we'll aim to do this as quickly as possible.

If you contribute to a language, please add yourself to the 'TranslatorAttributation' string. This will appear on the 'About' box if your translation is being used.

Formatting
----------

SyncTrayzor uses [SmartFormat.NET](https://github.com/scottrippey/SmartFormat.NET) for formatting strings. This allows you to specify plurals, lists, etc, according to the rules of your language.

[The SmartFormat.NET wiki has full documentation](https://github.com/scottrippey/SmartFormat.NET/wiki). 

SyncTrayzor uses the 'short' form of the syntax type (e.g. 'p' rather than 'plural', 'l' rather than 'list', etc). There is no need to manually specify a language (e.g. `{0:p(ru):банан|банана|бананов}`) since SyncTrayzor adds this for you. Just use e.g. `{0:p:банан|банана|бананов}`.

### Plurals

Plurals are specified using the syntax:

> { **Number** : p : **singular** | **plural** *| more...* }

| Number | singular | plural | *more...* |
|--------|----------|--------|-----------|
| Any Number, like `int` or `double` | the singular text | the plural text | *more plural forms* |

e.g. `{0:p:1 file|{} files}`

## Lists

Lists are specified using the syntax:

> { **IEnumerable** : l : **template** | **spacer** *| finalSpacer* }

| IEnumerable | template | spacer | *finalSpacer* |
|-------|------------|----------|---------------|
| Any `IEnumerable` | required | required | *optional* |

* **template** will be repeated for each item
* **spacer** will be added after each item except the last
* *finalSpacer* if supplied, will replace the very final **spacer**

e.g. `{0:l:{}|, |, and}` (might produce 'file1, file2, and file3')

Process
-------

The source language is English. When a new feature which adds strings is merged into the `develop` branch, I'll push the updated source resources file to Transifex (using `rake tx:push`). One release cycle may therefore see several updates to the source language's strings.

During the release process any updates to existing languages, and any new langauges which are complete or almost complete, will be incorporated (using `rake tx:pull`).

If you want to test a specific translation within SyncTrayzor, you can start it with the `culture` flag, e.g. `SyncTrayzor.exe -culture=de` or `SyncTrayzor.exe -culture=fr-FR`. 

Contributors
------------

Many thanks for everyone who's contributed towards the translation effort! You are:

 - Chinese (China)
   - [Honpan Lung](https://www.transifex.com/accounts/profile/nebulakl/)
   - [Radium](https://www.transifex.com/accounts/profile/ztl8702/)
 - Czech:
   - [Václav Obrtlík](https://www.transifex.com/accounts/profile/chucic/)
 - Dutch:
   - [Heimen Stoffels (Vistaus)](https://www.transifex.com/accounts/profile/Vistaus/)
   - [Thomas den Hollander](https://www.transifex.com/accounts/profile/ThomasdenH/)
   - [Nils](https://www.transifex.com/accounts/profile/noodle_/)
 - French:
   - [princejosuah](https://www.transifex.com/accounts/profile/princejosuah/)
   - [lpoujol](https://www.transifex.com/accounts/profile/lpoujol/)
   - [Martin Erpicum](https://www.transifex.com/accounts/profile/tintamarre/)
 - German:
   - [Adrian Rudnik (kreischweide)](https://github.com/kreischweide)
   - [Wasilis Mandratzis-Walz](https://www.transifex.com/accounts/profile/beonex/)
   - [Kai-Uwe Lankenau](https://www.transifex.com/accounts/profile/KaiUwe/)
   - [Pascal](https://www.transifex.com/accounts/profile/HotPizzaBox/)
 - Greek:
   - [alexxtasi](https://www.transifex.com/accounts/profile/alexxtasi/)
   - [Wasilis Mandratzis-Walz](https://www.transifex.com/accounts/profile/beonex/)
 - Hungarian (Hungary)
   - [DirektX](https://www.transifex.com/accounts/profile/DirektX/)
 - Italian (Italy):
   - [Stefano Stucchi](https://www.transifex.com/accounts/profile/stukdev/)
 - Japanese
   - [n13i](https://www.transifex.com/accounts/profile/n13i/)
 - Portuguese (Brazil)
   - [Marcos Portnoi](https://www.transifex.com/accounts/profile/locksmith/)
 - Russian:
   - [Ivan Lapenkov](https://www.transifex.com/accounts/profile/Editor/)
 - Spanish (Spain):
   - [Diego Sierra (warpito)](https://www.transifex.com/accounts/profile/warpito/)

The following languages have been removed, due to their completion falling below the 75% threshold:

 - Slovak:
   - [Lukáš Černý](https://www.transifex.com/accounts/profile/5c0/)
 - Catalan (Valencia)
   - [Carlos de Andrés](https://www.transifex.com/accounts/profile/cardean/)
