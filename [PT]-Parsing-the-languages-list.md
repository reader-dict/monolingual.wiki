```python
"""
Parse the portuguese languages HTML files.
Used to generate "wikidict/langs/pt/langs.py".

Save the HTML files into "a-l.html" and "m-z.html" and run that script.
It will output a Python dict you will have to copy/paste.
"""
import re
from operator import itemgetter

with open("a-l.html") as fh1, open("m-z.html") as fh2:
    content = fh1.read() + fh2.read()

pattern = r'<li><a[^>]+>([^\<]+)</a>: <a[^>]+>([^\<]+)</a>'
matches = re.findall(pattern, content)
print("langs = {")
for lang, iso in sorted(matches, key=itemgetter(1)):
    print(f'    "{iso}": "{lang}",')
print("}")

print(f"# {len(matches):,}")
```