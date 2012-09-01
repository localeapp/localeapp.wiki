In the development environment, the Locale Gem [defaults to](Configure-the-Locale-Ruby-Gem) refreshing translations on every request. If you have a staging server set up it's, useful to have it displaying the latest translations so your writers can see how their copy is looking. However, in staging and production you obviously wouldn't want to refresh them on every request.

The solution is running the Locale Gem in *daemon mode*, and having it fetch new translations in the background every so often.

# Disable Polling

Edit `config/initializers/localeapp.rb`, and turn off polling for the staging and production environments by making sure the following array is empty, or only contains "development":

    config.polling_environments = [:development] # Doesn't include :staging or :production

# Start the Daemon

Run the Locale daemon using:

    localeapp daemon

Rails' web processes will automatically reload translations when they see there are new ones. The daemon also has two options:

- `-b` runs the daemon in the background, and creates a pid file in `tmp/pids/localeapp.pid`.
- `-i n` changes the polling interval to *n* seconds from the default of 5.