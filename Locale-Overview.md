# Locale Overview

Locale is a service that makes it easy for translators and copywriters to change the text in ruby applications. [Localeapp.com](http://localeapp.com) is an easy-to-use editor for the [YAML translation files](http://guides.rubyonrails.org/i18n.html#how-to-store-your-custom-translations) inside your applications. Writers simply log on, update text in one of your supported languages, and the changes are reflected on your site.

![Overview](https://s3.amazonaws.com/Locale-Documentation/overview/overview.jpg)

Locale has an easy-to-use editing interface, and makes life easier for copywriters, translators and developers alike.

![Editing Interface](https://s3.amazonaws.com/Locale-Documentation/overview/1.jpg)

## Writers & Developers

A Locale project represents a Ruby application, and multiple writers and developers can be assigned to it. It's the ideal buffer between the two groups - writers don't have to deal with obscure file formats and confusing filesystems, and developers don't have to manually check files submitted by non-devs (or even worse, pile through Word documents and constantly recompile the translations files manually).

Even for applications with only one language, Locale streamlines the copywriting process and enables writers and developers to stick to what they're good at.

## Synchronising Copy

Locale works by synchronising the YAML translation files between your application and the localeapp.com editor. While you can import/export these files manually if you like, we provide a Ruby Gem to do all the hard work.

![Synchronising Copy](https://s3.amazonaws.com/Locale-Documentation/overview/sync.jpg)

The Gem registers new translation keys as developers add them, and fetches new translations back to the development environment as soon as they are written. It can even be used in a staging environment so writers can see the results of their changes immediately.