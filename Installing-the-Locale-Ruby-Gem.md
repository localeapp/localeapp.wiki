The Locale Ruby Gem can be installed in Ruby on Rails 3 and 2.3 applications, as well as for standalone Ruby apps.

# Rails 3

Add the localeapp gem to your `Gemfile` and install it:

    echo "gem 'localeapp'" >> Gemfile
    bundle install

Create a project on localeapp.com and get the api key. Then run:

    bundle exec localeapp install <YOUR_API_KEY>

This will check everything looks good and create
`config/initializers/localeapp.rb` for you.

# Rails 2.3

Define localeapp in `config/environment.rb`:

    config.gem 'localeapp'

Install the gem:

    rake gems:install

Create a project on localeapp.com and get the api key. Then run:

    localeapp install <YOUR_API_KEY>
    
# Non rails projects

Install the gem and run:

    localeapp install --standalone <YOUR_API_KEY>
    
This will create a `.localeapp` directory for your configuration files.

# Public projects

Install the gem and run:

    localeapp install --github <YOUR_API_KEY>

This will create a skeleton project you can push to `<your_gem>-i18n` on
github.  You get a `.localeapp` directory for your configuration files, a
`locales` directory for the yaml, a `.gitignore` file that ignores `.localeapp`
and a `README.md` explaining to translators how to find the project on
localeapp.com.