```python
"""
Parse the french languages HTML file.
Used to generate "wikidict/langs/fr/langs.py".

Save the HTML file into "file.html" and run that script.
It will output a Python dict you will have to copy/paste.
"""
import re

with open("file.html") as fh:
    content = fh.read()

pattern = r'<td><span [^>]+>([^<]+)</span></td>\s+<td [^>]+><a [^>]+>([^<]+)</a></td>'
matches = re.findall(pattern, content)
print("langs = {")
for iso, lang in sorted(matches):
    print(f'    "{iso}": "{lang}",')
print("}")

print(f"# {len(matches):,}")
```