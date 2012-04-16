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
config.polling_interval = 60
```

```
# when new translations have been downloaded, reload I18n
config.reloading_environments << :production
```

```
# send missing translations to Locale in production
config.sending_environments << :production
```

