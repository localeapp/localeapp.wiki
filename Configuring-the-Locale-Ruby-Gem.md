When the Locale Ruby Gem is installed in a Ruby on Rails project, the file `config/initializers/localeapp.rb` is created. By default, it just stores the application's Locale API Key, but other options can be specified here too. A typical Locale config might look like this:

    require 'localeapp/rails'

    Localeapp.configure do |config|

      config.api_key = '3HO2xUorlN94OqZ0jLBeBzcCJaedhsffnk0LQre7V7WX8zTzjX'

      config.sending_environments = [:development]
      config.reloading_environments = [:development, :staging]
      config.proxy = "http://my.proxy.com:888"

    end

# Sending Environments

By default, your Ruby on Rails application will only send newly created translation keys when running in the development environment. When a page is refreshed locally, any unpopulated keys are sent to the app's corresponding [localeapp.com](http://localeapp.com) project. If this doesn't fit your needs, you can turn key sending off completely:

    config.sending_environments = [] # Never send missing keys

If you have a custom name for your development environment, or want to send missing keys from another environment, just add it to the array:

    config.sending_environments = [:test, :staging] # Send missing keys in test and staging

# Reloading Environments

Rails' development environment also reloads translations from [localeapp.com](http://localeapp.com) by default on every request - similarly to it how reloads the code for your controllers and models every time. If you don't want this, simply add the following config key and assign it an empty array.

    config.reloading_environments = []

You could specify that your staging environment reloads translations on every hit, but this is not optimal. Locale has a much better [solution for staging and production servers](Update-Translations-on-a-Staging-Server) already built in.

    config.reloading_environments = [:staging] # Not recommended
    config.reloading_environments = [:production] # Definite no-no!

# Proxy Servers

If you need the Locale Gem to go through a proxy server to communicate with [localeapp.com](http://localeapp.com), simply add your server and port:

    config.proxy = "http://my.proxy.com:8888"