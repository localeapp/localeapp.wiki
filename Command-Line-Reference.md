The Locale Gem has a number of functions available on the command line:

Global Options:

- `--help`
- `--version`

Commands:

- `add` sends the key and content to localeapp.com;
- `daemon` runs a simple daemon which checks for new translations in the background;
- `help` shows a list of commands or help for one command;
- `install` creates new configuration files and confirms key works;
- `pull` pulls all translations from localeapp.com;
- `push` pushes a translation file or directory to localeapp.com; and
- `update` gets any changes since the last poll and updates the YAML files.

# Create Translations

You can create translations on the command line by running:

    localeapp add key.name en:"test content" es:"spanish content"

You must provide at least one translation and the locale code must already
exist in the project.

# Import Existing Translations

To import existing translations, do:

    localeapp push config/locales/en.yml

This will queue importing the file. The projects pages on localeapp.com will
automatically refresh so you can see the import progress.

If you've more than one locale to import you can zip up the yml files. Both
localeapp.com and the localeapp import command accept zip files.