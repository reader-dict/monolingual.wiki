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

## Finalizing

Run that script:

```python
# File: parenthesis.py
import json
import re
import sys


with open(sys.argv[1]) as fh:
    words = json.load(fh)

seen = set()
pattern = re.compile(r"(\([A-Z]+[^\)]+\))")
for word, definitions in words.items():
    for definition in definitions[2]:
        if isinstance(definition, str):
            for m in pattern.findall(definition):
                if m not in seen:
                    print(m, repr(word))
                    seen.add(m)
        else:
            for subdef in definition:
                for m in pattern.findall(subdef):
                    if m not in seen:
                        print(m, repr(word))
                        seen.add(m)
```
Use it like:
```shell
python parenthesis.py data/$LOCALE/data.json
```
It will output all words in parenthesis (most of them are templates), just check that nothing seems weird: else it will mean that you have another template to handle :)