The Locale Ruby Gem can be installed on Ruby on Rails 2.3, 3, and 4 applications, as well as standalone Ruby projects.

# Ruby on Rails 3 & 4

Add the Locale Gem to your `Gemfile` and install it:

    echo "gem 'localeapp'" >> Gemfile
    bundle install

Create a new project on [localeapp.com](http://localeapp.com), and you'll be presented with an [API Key](localeapp/wiki/Find-Your-API-Keys) for the project. Connect your application to Locale by running:

    bundle exec localeapp install <YOUR_API_KEY>

That's it! The installer creates the file `config/initializers/localeapp.rb`, which holds your API Key and any [configuration options](localeapp/wiki/Configuring-the-Locale-Ruby-Gem).

# Ruby on Rails 2.3


Add the Locale Gem to `config/environment.rb`:

    config.gem 'localeapp'

Then install it:

    rake gems:install

Create a new project on [localeapp.com](http://localeapp.com), and you'll be presented with an [API Key](localeapp/wiki/Find-Your-API-Keys) for the project. Connect your application to Locale by running:

    localeapp install <YOUR_API_KEY>

That's it! The installer creates the file `config/initializers/localeapp.rb`, which holds your API Key and any [configuration options](localeapp/wiki/Configuring-the-Locale-Ruby-Gem).

# Standalone Ruby Projects

Install the gem on your system:

    gem install localeapp

Create a new project on [localeapp.com](http://localeapp.com), and you'll be presented with an [API Key](localeapp/wiki/Find-Your-API-Keys) for the project. Then run:

    localeapp install --standalone <YOUR_API_KEY>
    
This will create a `.localeapp` directory to hold your configuration files.

# Public Projects

Locale's public projects can be viewed and translated by GitHub users, and are completely free and unlimited. Here's how to get started with one.

First, make sure that the Locale Gem is installed on your system:

    gem install localeapp

Then, create a new public project on [localeapp.com](http://localeapp.com), and you'll be presented with an [API Key](localeapp/wiki/Find-Your-API-Keys) for the project. Now run:

    localeapp install --github <YOUR_API_KEY>

This will create a skeleton project that you can push to GitHub. If the translations are for a Ruby gem project, the name format `<your_gem>-i18n` is recommended.

The skeleton contains:

- a `.localeapp` folder for your configuration files;
- a `locales` folder for the YAML translation files;
- a `.gitignore` file that ignores `.localeapp`; and
- a `README.md` explaining to translators how to find the project on [localeapp.com](http://localeapp.com).