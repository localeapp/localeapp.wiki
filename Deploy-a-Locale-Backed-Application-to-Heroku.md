**Localeapp is now available as a** [private beta heroku addon](https://addons.heroku.com/localeapp)

The `localeapp` gem only works on Heroku's `cedar` stack (or more recent).

Depending on your app's needs, there are 2 main strategies :

## 1. The local development strategy

This is the default workflow : 

1. Use Locale and the localeapp gem in development mode
2. Commit your YAML files
3. Deploy your app to Heroku

Missing translations and updated translations will not be synced automatically, you must deploy your app and the comitted YAML files in order to refresh your translations in production.


## 2. The "live reload" strategy

In this workflow, the app will periodically reload translations from Locale.

Add the following lines to your `config/initializers/localeapp.rb` :


```
# allow localeapp to check for new translations in production
config.polling_environments << :production
```
  
```
# the number of seconds to wait between checking for new translations
# enter `0` to check on every request
config.poll_interval = 60
```

```
# when new translations have been downloaded, reload I18n
config.reloading_environments << :production
```

```
# send missing translations to Locale in production
config.sending_environments << :production
```

The last step is to have heroku pull the latest translations when it starts or restarts the dyno. At the end of ````config/initializers/localeapp.rb```` add:

````ruby
if Rails.env.production?
  Localeapp::CLI::Pull.new.execute
end
````

If you run in production somewhere else then you could set an environment variable using something like ````heroku config:set RUNNING_ON_HEROKU=1```` and test for that rather than ````Rails.env.production?````

Please note that the `localeapp daemon` will not work on Heroku since all processes run on distinct virtual machines.

## Doing something after updating translations

Sometimes and depending on your application, you might need to perform some action right after the translations were updated. One example is if you have translations compiled in you JS assets and need those to be updated  (e.g. while using I18n.js to create single page apps). You can do this by putting the following code before you configure Localeapp in localeapp.rb:


    module Localeapp
      class Updater
        alias_method :default_update, :update
        def update(data)
          default_update(data)
          #your custom code goes here
        end
      end
    end