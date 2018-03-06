## Overview

DMPRoadmap uses the FastGettext gem for managing internationalization. Several of the gems however continue to use the standard Rails I18n system so their specific translations files continue to reside in the `config/locales/` directory.

FastGetText stores translations in the `config/locale` directory. This directory contains the master app.pot file and various subdirectories containing available translations. Those subdirectories each contain their own app.po file.

The current list of translations offered are:
- Deutsch
- English (Great Britain)
- English (United States)
- Español
- Français

Coming soon: 
- 日本語 
- Português (Brasil)

To add a new language or update an existing translation you can follow one of two routes. The first is via an online web portal system called Pootle and the other is to manually update the app.po file directly. Please refer to the following sections for instructions:
- [Translations through the Pootle web portal](https://github.com/DMPRoadmap/roadmap/wiki/Translating-through-the-Pootle-web-interface)
- [Translations made directly to the app.po files](https://github.com/DMPRoadmap/roadmap/wiki/Translations-directly-through-the-app.po-files)

Several of the plugins/gem files used by the DMPRoadmap system still use the Rails i18n system for translations. These files must also be updated. 
- [Translating DMPRoadmap plugins](github.com/DMPRoadmap/roadmap/wiki/Translating-plugins)

## Steps to activate/enable a new translation

The list of which translations are available to your users is controlled by the `languages` database table. To make a translation available to your users:
1. Run the following rake task to add the language: `rake gettext:add_language[ja,日本語]`. If you want the translation to be the default for your application, provide an additional argument at the end of the command: `rake gettext:add_language[ja,日本語,1]`. This will make the new language the default. 

To remove a translation:
1. Run the following rake task: `rake gettext:remove_language[ja]`

Note: If the app.po files are new or have been updated you should restart your application to ensure that the new copy is being used by the application.