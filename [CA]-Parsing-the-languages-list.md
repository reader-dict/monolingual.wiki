```python
"""
Parse the catalan languages HTML file.
Used to generate "wikidict/langs/ca/langs.py".

Save the XML file into "ca.xml", the HTML file into "file.html" and run that script.
It will output a Python dict you will have to copy/paste.
"""
import re
import xml.etree.ElementTree as ET

tree = ET.parse("ca.xml")
root = tree.getroot()

languages = {}
for l in root.iter("language"):
    iso = l.get("type")
    name = l.text
    languages[iso] = name

with open("file.html") as fh:
    lines = fh.read()

# Strips the newline character
pattern = re.compile(r'.*"s2">"([^"]+)"')
count = 0
iso = name = ""
for line in lines:
    line = line.strip()
    if line.startswith('<span class="n">c</span>'):
        m = pattern.match(line)
        iso = m.group(1)
    elif line.startswith('<span class="n">nom'):
        m = pattern.match(line)
        name = m.group(1)
        if iso:
            languages[iso] = name

print("{")
for iso, lang in sorted(languages.items()):
    print(f'    "{iso}": "{lang}",')
print("}")

print(f"# {len(languages):,}")
```