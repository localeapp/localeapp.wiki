
## Is it possible to export translations into multiple files?

(eg: en.devise.yml, en.routes.yml, en.views.yml, etc...)

### TL;DNR

No. The organization of your translations should be about how you structure your keys, **not** which files you put your translations in.

### TL;DR

#### The problem

The issue of exporting translations into multiple files comes up quite frequently. Some of our competitors support this functionality because their focus is on producing translation files. Locale's focus is on improving developer productivity by not having to think about how to produce translation files.

The basic premise for this "feature" is that your project grows to include so many translations that managing them becomes a huge maintenance hassle. So how does any good developer manage this complexity? By refactoring of course!

So, splitting translations out in to multiple files, supposedly breaking them down by namespace gives the developer a smaller file to work and a temporary sense of being able to manage this big translation behemoth.

It's this very desire to handle translation complexity that draws developers to Locale in the first place, and indeed, simplifying i18n and l10n for developers is our priority numero uno. We live by this mantra.

#### The solution

Once you start managing your translations with Locale, there should be no reason to ever edit your YAML files manually.

Searching or navigating for translations happens within the Locale interface as does deleting, renaming and moving entire namespaces.

I like to think of the translation files that are produced in a similar way to how I think of a database : it's just a data store and as long as I can interact with it in my app, I don't care what the internal storage format is.

Think about it this way : we're actually removing an additional step which is tracking wich translations belong in which file!

Also, we're not complicating our UI by making you choose which file each translation needs to be stored in nor are we complicating our syncing algorithm that would also need this information. Bazinga! 