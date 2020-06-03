## Find Sections and Templates

You first need to find the right `head_sections`and `section_level`. Then: 

```shell
DEBUG=1 WIKI_DUMP=20200501 python -m scripts --fetch-only --locale "$LOCALE"
```

Two files are created: `sections.txt` and `templates.txt`.

## Add Tests

Have a look at `sections.txt` first, and then at `templates.txt`.
When you find a new section or template, add a test (you can have a look at existant tests for CA, FR, PT or SV).

You can also get the definition quickly for a workd and see the formatting:

```shell
python -m scripts --locale "$LOCALE" --raw --get-word "word"
```