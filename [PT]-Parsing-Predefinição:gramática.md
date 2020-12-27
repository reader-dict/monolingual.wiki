```Python
import re
import requests
from bs4 import BeautifulSoup


def get_soup(url):
    req = requests.get(url)
    page = req.content
    soup = BeautifulSoup(page, features="html.parser")
    return soup

def get_text(url):
    soup = get_soup(url)
    div = soup.find("span", "form-of-definition")
    res = div.text.replace(" term", "")
    res = res.replace(" [Term?]", "")
    return res

ROOT = "https://pt.wiktionary.org"
url = ROOT + "/wiki/Predefinição:gramática"
soup = get_soup(url)
maindiv = soup.find("div", "mw-parser-output")
divs = maindiv.findAll("div", attrs={'class': None})

count = 0
print("{")
for div in divs:
    lis = div.findAll("li")
    for li in lis:
        sarray = li.text.split("→")
        abbr = sarray[0].strip().strip("{").strip("}").split("|")[1]
        ext = sarray[1].strip()
        print(f'    "{abbr}": "{ext}"')
        count += 1
print("}")      


print(f"# {count:,}") 
```