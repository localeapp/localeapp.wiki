Different languages vary in the way they display plural forms. Most western languages have a singular and a plural form, Russian has 5 plural forms and some asian languages such as Chinese and Japanese do not pluralize at all.

To use pluralization in your rails app, an excellent place to start is by reading the [Rails Guide on Pluralization](http://guides.rubyonrails.org/i18n.html#pluralization).

Locale gets its plural rule definitions from the [Unicode Common Locale Data Repository (CLDR)](http://unicode.org/repos/cldr-tmp/trunk/diff/supplemental/language_plural_rules.html).

## Creating a pluralized translation

There are 2 ways of creating a pluralized translation in Locale :

1. Create a translation containing the string `%{count}`

	ex: `"There are %{count} kittens"`

1. Create a translation who's key ends in one of the following CLDR plural rule names : 

	- zero
	- one
	- two
	- few
	- many
	- other

	ex: `kittens.one` or `kittens.other`

### Forcefully adding a pluralization

If you *absolutely* must add a pluralization key that isn't defined for your locale by the CLDR (read below why this isn't a good idea), use the `localeapp` CLI.

__Example__: adding a "zero" pluralization for the "views.kittens.pagination" translation in French :


	$ bundle exec localeapp add views.kittens.pagination.zero fr:"Il n'y a pas de châtons"


## Do's & Don'ts

- *__DO__ always include the `%{count}` variable, even for `one` and `zero` keys.*

  Some locales have pluralization rules that you may not be aware of.

  Take the case of this French pluralization :

		I18n.t(:kittens, count: 1, locale: :fr)
		=> "1 châton"

		I18n.t(:kittens, count: 2, locale: :fr)
		=> "2 châtons"

  Everything behaves as we'd expect, however, if `:count` is 0, the result should be

		I18n.t(:kittens, count: 0, locale: :fr)
		=> "0 châton"

  This is because French uses the singular (`one`) form for 0. Had we not included `%{count}` in our translation and just hardcoded `1`, the result would have incorrectly been :

		I18n.t(:kittens, count: 0, locale: :fr)
		=> "1 châton"


- *__DON'T__ use the `zero` key to display a "no results" message.*

	This is a very common misuse of pluralization; the main misconception being that we can use the value of the `zero` pluralization to display a special message in our app. This is misleading for translators who might not even have pluralizations in their locale (Chinese, Japanese etc…). A `no_results` translation is always clearer and doesn't need to infer meaning from a numeric value.

- *__DON'T__ combine pluralization keys with other keys*

	Locale only recognizes pluralization keys from the CLDR (specified above) and will not let you mix CLDR plural names with other keys.


## Adding locale specific pluralization rules to your app

The [ruby-cldr](https://github.com/svenfuchs/ruby-cldr) repo is an excellent source of pluralization rules.

Place your rules file in `config/locales` and in a new initializer, include the pluralization module :

    I18n::Backend::Simple.include(I18n::Backend::Pluralization)

   