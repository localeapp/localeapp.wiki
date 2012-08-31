# Public projects

Locale's public projects can be viewed and translated by GitHub users, and are completely free and unlimited. Here's how to get started with one.

First, make sure that the Locale Gem is installed on your system:

    gem install localeapp

Then, create a new public project on [localeapp.com](http://localeapp.com), and you'll be presented with an [API Key](localeapp/wiki/Find-Your-API-Keys) for the project. Now run:

    localeapp install --github <YOUR_API_KEY>

This will create a skeleton project that you can push to GitHub. If the translations are for a Ruby gem project, the name format `<your_gem>-i18n` is reccommended.

The skeleton contains:

- a `.localeapp` folder for your configuration files;
- a `locales` folder for the YAML translation files;
- a `.gitignore` file that ignores `.localeapp`; and
- a `README.md` explaining to translators how to find the project on [localeapp.com](http://localeapp.com).