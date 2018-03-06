This section explains how to administer an installation of DMPRoadmap

## Languages/Translations

The list of which translations are available to your users is controlled by the `languages` database table. To make a translation available to your users:
1. Run the following rake task to add the language: `rake gettext:add_language[ja,日本語]`. If you want the translation to be the default for your application, provide an additional argument at the end of the command: `rake gettext:add_language[ja,日本語,1]`. This will make the new language the default. 

To remove a translation:
1. Run the following rake task: `rake gettext:remove_language[ja]`

Note: If the app.po files are new or have been updated you should restart your application to ensure that the new copy is being used by the application.

See the [Translations guide](https://github.com/DMPRoadmap/roadmap/wiki/Translations) for details on updating and creating translation files

## [Registering OAuth Providers](OAuth-Providers) ##