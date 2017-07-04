Arrays
------

Create a translation like this and localeapp will transform it in a
list-translation, highlighting it by changing font and
background-color.

your.translation.key:
``` yaml

---
- lorem
- ipsum
- dolores
```

Translations like this will be available as an array `%w[lorem ipsum
dolores]` right when called in your rails app
`t('your.translation.key')`.

Note that the corresponding YAML structure in you en.yml will look
like this:

``` yaml
en:
  your:
    translation:
      key:
      - lorem
      - ipsum
      - dolores
```

Example usages: Rails uses this for its array of week days.

_Tips:_

It's recommended to add some safety features in your app. Otherwise a
misstranslated/missformated translation could 500-break your app. You
could, for example, always call the key with a default
`t('your.translation.key', default: [])`. In addition you could wrap it
in a helper:

``` ruby
def keywords
  keywords = I18n.t('my.seo.keywords', default: [])
  keywords.is_a?(Array) ? keywords : []
end
```

Booleans
--------

Push a translation like this:
``` yaml
en:
  your:
    translation:
      key: true
```

Localeapp will use a select field, whose options are "True" and
"False".
