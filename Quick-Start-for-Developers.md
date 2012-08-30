[Locale](localeapp/wiki/Locale-Overview) enables writers to edit the copy in your Ruby on Rails application. This gem bridges your app with the service at [localeapp.com](http://localeapp.com), so that translations are automatically kept in sync. It sends new translation keys to the service to be written, and retrieves translations back to the development environment whenever they're filled in.

## Installation

Add the Locale Gem to your Ruby on Rails 3 `Gemfile` and install it:

    echo "gem 'localeapp'" >> Gemfile
    bundle install

Create a new project on [localeapp.com](http://localeapp.com), and you'll be presented with an [API Key](localeapp/wiki/Find-Your-API-Keys) for the project. Connect your application to Locale by running:

    bundle exec localeapp install <YOUR_API_KEY>

That's it! The installer creates the file `config/initializers/localeapp.rb`, which holds your API Key and any [configuration options](localeapp/wiki/Configuring-the-Locale-Ruby-Gem). You can also install the gem with [Ruby on Rails 2 and pure Ruby applications](localeapp/wiki/Installing-the-Locale-Ruby-Gem).

## Next Steps

Your Ruby on Rails application is now set up to synchronise translations with [localeapp.com](http://localeapp.com). Next, you might want to:

- [Add translators to your project]()
- [Import existing content](localeapp/wiki/Import-Existing-Translations)
- [Set Locale up on your staging server](localeapp/wiki/Update-Translations-on-a-Staging-Server)