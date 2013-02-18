#Translating with Locale

---

Once you have signed up for Locale and been added to or created a project, you can start translating the translation keys associated with the application. I will first describe some of the features of the interface and then provide a short tutorial on how to translate a key.

##Features of the Interface

The Locale interface has been created to make translating your keys as easy as possible. There are many features we have included which help make this process as easy as possible.

###Hierarchical Layout

The hierarchical layout of the keys within your app make it extremely easy to search for, and find the key you want to translate. The left bar displays all of the keys within the current namespace (this defaults to the root namespace which contains all namespaces and keys). The current namespace can be changed by selecting one from the list or searching for one in the search bar at the top of the left hand bar.
There are two different icons that are used when displaying a key or namespace. A folder icon represents a namespace and can be *opened* to view the keys or namepsaces within it. And a file icon represents a key.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/translating-with-locale/HLayout0400p.jpg)
![](https://s3.amazonaws.com/Locale-Documentation/tutorials/translating-with-locale/HLayout1400p.jpg)

###Complete/Incomplete

Translations that are complete will be labelled with a green tick on the far right hand side of the field. Similarly, translations that are incomplete will be labelled with an orange exclamation mark. An incomplete key is automatically set to complete if you enter a value into the field and click 'Update'.
You can mark a key as incomplete by clicking the complete label and selecting 'Mark as incomplete'. You may want to do this to mark a translation that has already been completed to be changed/updated.
When viewing your available locales, you will see the total number of incomplete keys for that locale as a number next to the bar. The bar represents the percentage of keys that are complete in a given locale.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/translating-with-locale/CompleteIncomplete0400p.jpg)

###Search for Keys

You can search for a key by typing the name into the search bar at the top of the left hand bar. This will display all keys that contain the word you specify.

**Points to remember when searching for keys**

If you can, only use one word. Using multiple words with spaces will very rarely return you a useful result.
Also, if you know the path to a namespace that you want to view, use fullstops ('.') as separators as this is the correct syntax and will give you the best results. Searching using pathnames with spaces as separators will not return you the results you are after.

![](https://s3.amazonaws.com/Locale-Documentation/tutorials/translating-with-locale/CompleteIncomplete0400p.jpg)

##Basic Concept

All of the keys associated with your project will be displayed in the user interface. These will be the keys that are present in your YAML file that you either imported or was automatically created with locale. You can then translate any key in any language that you choose.


##Process

Once you have created yourself a project, or have been added to one, you will see it on your homepage. Select it to start translating.

Once selected, you will be presented with the locales that are available for your project, select one to start translating the keys associated with it.
If you have imported a YAML file then all the keys present in that file will be visible in the Locale interface.
If you have imported nothing and you are starting from scratch, there is a guide on how to import YAML files here -> [Importing and Exporting Translation Files](Import-&-Export-Translations-Files). Alternatively there is a guide on how to add keys here -> [Adding Keys to a Project](Add-Keys-to-Projects).

If you have added no content for the default locale then we advise that you do that first as any subsequent translations in other locales will be based upon the translations in the default locale.

We will assume that you have keys to translate from this point.

To add content to a locale, firstly you will need to choose a key you wish to translate.
To add the translation content for a key, simply click in the field to the right of the key name and enter the content. Once you have completed this, you can either click 'Update' and the value you entered for that key will be saved, or you can press 'Cancel' and revert to content that was previously there.
Any saved changes will be visible almost instantly in your application.

Once you click 'Update', you will then see that that key is marked as complete as described at the top of this page.

Once you have populated your default locale or just feel its time to expand the number of languages you are supporting you will need to add a new locale.
As with everything in Locale, the process is extrememly easy.

*1.Simply select Dashboard from the drop down menu at the top of the interface. You will then be shown all of the locales you are currently using.*

*2.To add a new one, simply click the plus button near the top left of the screen, then select the locale, at this point you can also select a region. For example, en-US or en-GB.*

*3.Once you click OK, this locale will be added to the list and any libraries that have translations in that locale will be automatically populated.*