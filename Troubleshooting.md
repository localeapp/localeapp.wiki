This document is a constant work-in-progress and will be completed in the future.

#### 1. Error: invalid byte sequence in US-ASCII
Make sure you have your `$LANG` environment variable set to `en_US.UTF-8`. If not, enter:

    $ export LANG=en_US.UTF-8

Or, to set it for one command only (e.g. inside a script or a superserver):

    $ LANG=en_US.UTF-8 localeapp pull

#### 2. Error: Timestamp too old
**TL;DR**: run `localeapp pull` and/or disable automatic polling in production

Update actions retrieve new translations based on the last retrieve date (defined by the timestamp). This operation is quite heavy on our servers because it calculates a diff on the whole set of translations every time it happens. That's why we now reject those requests for periods longer than 6 months.

If you encounter such an error, please run `localeapp pull` prior to any "update" action ("pull" will retrieve all translations and update the timestamp, it's also a lot less server-load consuming as it does not).

If this happens in a production environment, please disable sending and polling as describe in [Configure the Locale Ruby Gem](https://github.com/Locale/localeapp/wiki/Configure-the-Locale-Ruby-Gem) (as it badly degrades your application's performances).