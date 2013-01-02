If you have imported nothing and you are starting from scratch, or you simply want to add additional keys to your project, there are a few way in which to do this.

##Using the user interface
Click the + button at the top of the screen and enter the name of the key. If you are *within* a namespace then that part of the pathname will automatically be present when you click the + button and will add the key to the namespace you are in.

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ShowingAutoPathname0400p.jpg)

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ShowingAutoPathname1400p.jpg)

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ShowingAutoPathname2400p.jpg)

You dont need to be *within* the namespace to add a key to it, simply type the path to the namespace you wish to add the key to. If any namespaces in the path you specify don't exist, they will be automatically added.

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ManualPathname0400p.jpg)

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ManualPathname1400p.jpg)

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ManualPathname2400p.jpg)

You will then be shown the key you have just created.

![](https://s3.amazonaws.com/Locale-Documentation/how-tos/add-keys-to-projects/AddKeys-ShowingNewKey400p.jpg)
		
##Using the command line
There are a couple of commands which you can use to add keys to your project.

* Creating a single key
* Importing a YAML file containing multiple keys

You can create a single key and add it to your project by typing

         localeapp add key.name locale:'value'

Simply replace key.name with the full path that you wish the key to have. You can specify the value for multiple locales within this command. For example, if you had an English and a French locale. You could type:-

        localeapp add key.name en:'english translation' fr:'french translation'

You can also import a YAML file containing keys into a project by typing

        localeapp push locale.yml

This will import keys into the locale that you specified. You will need to have the created the locale in your project before you import a YAML file for it. By replacing locale.yml with locales.zip, you can import multiple YAML files for different locales. There is a wiki page that fully explains importing YAML files, [Import & Export Translation Files](Import-&-Export-Translations-Files).
For other command line arguments and their uses see the wiki page [Command Line Reference](Command-Line-Reference).

##Points to remember when adding keys.

* You can not create a namespace that already exists as a key. For example, if you created a key, **bar** within the namespace **foo** => `foo.bar` you will not then be able use **bar** as a namespace. For example, `foo.bar.something` will not be created.

* You can not create a key that already exists as a namespace. So if you created `foo.bar.something`, you would not then be able to create `foo.bar` as **bar** already exists as a namespace.