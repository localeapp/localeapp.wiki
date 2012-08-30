You can import via localeapp.com or with the command line tool. To import
existing translations do:

    localeapp push config/locales/en.yml

This will queue importing the file. The projects pages on localeapp.com will
automatically refresh so you can see the import progress.

If you've more than one locale to import you can zip up the yml files. Both
localeapp.com and the localeapp import command accept zip files.