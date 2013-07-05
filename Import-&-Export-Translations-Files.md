# Importing Existing Translations

After creating a Locale project for your application. You can easily import any existing YAML translation files you may have.
There are two ways in which you can achieve this. Via the Locale user interface or via the command line.

## via User Interface
To do it via the user interface, simply choose `Imports` from the dropdown menu at the top of the page which is defaulted to `Dashboard`. After selecting `Imports` you will be greeted with your import history and you are given the option to `Import a file...`, the button for which is located in the top left corner of the page.
After selecting the button, you will be asked to select the YAML file from your machine. Once you have done that you can click `Import` and your translations will be added to your Locale project. Please note, you can also choose to import a .zip file containing multiple YAML files to save you importing each separately.

## via Command Line
To import the YAML file into your project via the command line, you can type:

    localeapp push foo.yml

Similarly, you can push a whole directory of YAML files, allowing you to import more than one file at once, e.g.:

    localeapp push config/locales/

# Exporting Translation Files
To export the translation files that comprise your project, simply select the dropdown menu at the top (defaulted to Dashboard) and click the Download (Zip) link.

This will download all the locales .yml files that are in your project as a zip file.