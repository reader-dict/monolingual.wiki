```python
import re
import requests
from bs4 import BeautifulSoup




def get_soup(url):
    req = requests.get(url)
    page = req.content
    soup = BeautifulSoup(page, features="html.parser")
    return soup

url = "https://en.wiktionary.org/wiki/Template:place"
soup = get_soup(url)
tables = soup.find_all("table", "wikitable")

columns = ["placetype", "article", "display", "preposition", "aliases"]
placetypes = {}
print("placetypes = {")
body = tables[0].find("tbody")
trs = body.find_all("tr")
trs.pop(0) # remove header
count_alias = 0
for tr in trs:
    tds = tr.find_all("td")
    tds = [t.text.strip() for t in tds]
    tds = dict(zip(columns, tds))
    if tds:
        placetype = tds.pop("placetype", None)
        aliases = tds.pop("aliases").split(',')
        placetypes[placetype] = tds
        print(f'    "{placetype}": {{ ', end='')
        for key in tds.keys():
            print(f'"{key}": "{tds[key]}", ', end='')
        print("},")
        for alias in aliases:
            if alias:
                count_alias +=1
                print(f'    "{alias}": {{ ', end='')
                for key in tds.keys():
                    print(f'"{key}": "{tds[key]}", ', end='')
                print("},")
print("}")

print(f"# {len(trs):,} + {count_alias:,} = {len(trs) + count_alias:,}")
       
print("\n\n")

body = tables[2].find("tbody")
trs = body.find_all("tr")
trs.pop(0) # remove header
print("qualifiers = {")
for tr in trs:
    tds = tr.find_all("td")
    tds = [t.text.strip() for t in tds]
    print(f'    "{tds[0]}": "{tds[1]}",')
print("}")

print(f"# {len(trs):,}")

```

