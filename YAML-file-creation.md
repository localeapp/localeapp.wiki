In version 1.9.3, Ruby's *Syck* engine for parsing YAML files was replaced with a new one called *Psych*. *Psych* is based on the C library [*libyaml*](http://pyyaml.org/wiki/LibYAML), and fixes a number of issues with its predecessor.

On [localeapp.com](http://localeapp.com) we're using Ruby 1.9.3 and *Psych* to generate YAML translation files. If you're running Ruby 1.9.3 or later, or have installed *Psych* manually, your local YAML files will look identical whether you export them using the web interface or running `localeapp pull` from the terminal.

If not, the Locale Gem will first fall back to the [*ya2yaml*](http://rubyforge.org/projects/ya2yaml/) library, and the files will look slightly different.