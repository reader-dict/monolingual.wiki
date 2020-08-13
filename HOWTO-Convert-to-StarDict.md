## Pre-requisite:

Install `dictzip`.

### GNU/Linux

```shell
sudo apt install dictzip
```

### macOS

Install [MacPorts](https://www.macports.org/install.php), and then:
```shell
sudo port install dict
```

### Windows

Download [dictzip.exe](https://github.com/Tvangeste/dictzip-win32/releases).

## Setup

```shell
sudo apt install dictzip
python -m pip install marisa_trie
git clone https://github.com/pettarin/penelope.git
cd penelope
```

## Conversion

The conversion (for the FR dictionary) is as easy as:
```shell
export LOCALE=fr
wget "https://github.com/BoboTiG/ebook-reader-dict/releases/download/${LOCALE}/dicthtml-${LOCALE}.zip"
python -m penelope -i "dicthtml-${LOCALE}.zip" -j kobo -o "dict-${LOCALE}.zip" -p stardict -f "${LOCALE}" -t "${LOCALE}" --dictzip-path "<dictzip executable path>"
```
And find the `dict-fr.zip` file. Just change the `LOCALE` to generate another language.