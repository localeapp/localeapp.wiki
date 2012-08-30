When the Locale Ruby Gem is installed in a Ruby on Rails project, the file `config/initializers/localeapp.rb` is created. By default it stores the application's Locale API Key, but other options can be specified here too.

# Automatically sending missing translations

Missing translations are automatically sent only in the development environment
by default. When a page is refreshed any missing translations will be sent to
localeapp.com.

If you want to disable sending missing translations in the development
environment then edit `config/initializers/localeapp.rb` to include:

    config.sending_environments = []

This is just an array, so you can configure it to match send in any environment
you wish.

# Disabling Reloading

Automatic reloading is only enabled in the development environment by default and
can be disabled in a similar way to polling and sending:

    config.reloading_environments = []