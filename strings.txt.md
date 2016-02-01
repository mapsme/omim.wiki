If you want to fix or add correct user interface localization, [strings.txt](https://github.com/mapsme/omim/blob/master/strings.txt) is a way to go.

Few things to remember:
* en language should always go first.
* Use comment tag so other translators can understand the context.
* Use tag to mark platform where translation is used.
* Map object translations are in a separate file [categories.txt](https://github.com/mapsme/omim/blob/master/data/categories.txt)
* Several translations in strings.txt like [food] [hotel] [shop] etc. are used to search by category. If you modify them then corresponding translation in [categories.txt](https://github.com/mapsme/omim/blob/master/data/categories.txt) should also be modified.

After you edit strings.txt, please commit your changes (suggested commit message is _[strings] Fixed <German> translations_), and then run tools/unix/generate_localization.sh script from repository root. It will generate correct translations which should be in a separate commit (for easier future merge/rebase). Suggested second commit message is _[strings] Generated translations_. 