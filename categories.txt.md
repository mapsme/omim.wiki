[categories.txt](https://github.com/mapsme/omim/blob/master/data/categories.txt) contains synonyms that are used by the search engine when searching for objects by their types.

For example:
```
amenity-supermarket
en:3Supermarket|grocery|3shop
ru:3Супермаркет|магазин
```

* Here amenity-supermarket is a map object type (multiple objects can be separated with the "|" symbol).
* Then goes the language code before the colon (en and ru in the example above), and one or more words after.
* A number before a word means _how many chars should be typed before suggestion with this word appears on a search screen_.
* If you add a synonym for a type, please take a look at the [types_strings.txt](https://github.com/mapsme/omim/blob/master/data/string/types_strings.txt) file which shows the displayed type name. In the above example, an object found by the query _shop_ may be shown to the user to have the type _Supermarket_. If the translation is not added to the types_strings.txt, however, the plain _amenity-supermarket_ will be shown. For more information on improving the localization, see [strings.txt](https://github.com/mapsme/omim/wiki/strings.txt).

Please note that our search is prefix-only and it takes delimiters into account. For example, if you type _market_ it will match _super-market_ or _super market_ but it won't match _supermarket_. However, the type of delimiter does not matter much, and _super-market_ will be the same as _super market_, so there's no need to add both synonyms.