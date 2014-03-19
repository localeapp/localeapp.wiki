#### 1. Error: invalid byte sequence in US-ASCII
Make sure you have your `$LANG` environment variable set to `en_US.UTF-8`. If not, enter:

    $ export LANG=en_US.UTF-8

Or, to set it for one command only (e.g. inside a script or a superserver):

    $ LANG=en_US.UTF-8 localeapp pull
