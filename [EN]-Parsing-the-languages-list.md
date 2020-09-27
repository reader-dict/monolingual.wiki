```python
"""
Parse the english languages HTML file.
Used to generate "scripts/langs/en/langs.py".

Save the HTML file into "file.html" and run that script.
It will output a Python dict you will have to copy/paste.
"""
import re

with open("file.html") as fh:
    content = fh.read()

pattern = r"<code>([^<]+)</code>\s*</td>\s*<td>\s*<a[^>]+>([^\<]+)</a>\s*</td>"
matches = re.findall(pattern, content)
print("langs = {")
for iso, lang in sorted(matches):
    print(f'    "{iso}": "{lang}",')
print("}")

print(f"# {len(matches):,}")
```