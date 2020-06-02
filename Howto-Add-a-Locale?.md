## Find Titles and Templates

```shell
DEBUG=1 WIKI_DUMP=20200501 python -m scripts --locale $LOCALE --fetch-only
>>> Fetching https://dumps.wikimedia.org/${LOCALE}wiktionary/20200501/${LOCALE}wiktionary-20200501-pages-meta-current.xml.bz2: OK [30,697,887 bytes]
>>> Uncompressing into pages-20200501.xml: OK [347,524,444 bytes]
>>> Processing data/ca/pages-20200501.xml ...
```

Two files are created: `sections.txt` and `templates.txt`.

## Add Tests

