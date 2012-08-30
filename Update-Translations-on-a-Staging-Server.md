In a staging setup, you configure the server to *not* poll every request and instead run localeapp in daemon mode to fetch updated translations. This is useful when you have more than one listener and don't want them to race to update the translations.

# Disable Polling

Edit config/initializers/localeapp.rb to include:

    config.polling_environments = []

# Start the Daemon

Run the daemon with:

    localeapp daemon

The listeners will automatically reload translations when they see there are
new ones. The daemon has two options:

  -b will run in the background and put a pid file in tmp/pids/localeapp.pid
  -i X will change the polling interval to X from it's default five seconds.