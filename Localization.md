Please Help!
------------

SyncTrayzor is fully internationalized, and is looking for translators willing to give up an hour (or less) of their time to provide translations.

> [!NOTE]  
> The original SyncTrayzor had translations hosted on Transifex. The current maintainer has no access to this project and cannot control its future. A new translation platform is currently being setup. While this is in progress, translations are frozen as is. Please do not edit the translations strings in this repository directly (except for bug fixing).
>
> The text below is fairly old and may no longer be relevant.

New languages have to be approved by a maintainer, but we'll aim to do this as quickly as possible.

If you contribute to a language, please add yourself to the 'TranslatorAttributation' string. This will appear on the 'About' box if your translation is being used.

Formatting
----------

SyncTrayzor uses [SmartFormat.NET](https://github.com/scottrippey/SmartFormat.NET) for formatting strings. This allows you to specify plurals, lists, etc, according to the rules of your language.

[The SmartFormat.NET wiki has full documentation](https://github.com/scottrippey/SmartFormat.NET/wiki).

Note that SmartFormat v2 used to support aliases for formatter options, e.g. you could write either 'p' or 'plural' for the plural-formatter. This is no longer supported since SmartFormat v3, and you must use the appropriate formatter name.

There is no need to manually specify a language (e.g. `{0:p(ru):банан|банана|бананов}`) since SyncTrayzor adds this for you. Just use e.g. `{0:p:банан|банана|бананов}`.

### Plurals

Plurals are specified using the syntax:

> { **Index** : p : **singular** | **plural** *| more...* }

| Index | singular | plural | *more...* |
|--------|----------|--------|-----------|
| Index of the placeholder | the singular text | the plural text | *more plural forms* |

e.g. `{0:p:1 file|{} files}`

## Lists

Lists are specified using the syntax:

> { **Index** : list : **template** | **spacer** *| finalSpacer* }

| Index| template | spacer | *finalSpacer* |
|-------|------------|----------|---------------|
| Index of the placeholder | required | required | *optional* |

* **template** will be repeated for each item
* **spacer** will be added after each item except the last
* *finalSpacer* if supplied, will replace the very final **spacer**

e.g. `{0:list:{}|, |, and}` (might produce 'file1, file2, and file3')

Process
-------

> [!WARNING]  
> This process is outdated and no longer exists. To be updated with the new process.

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
