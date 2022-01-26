---

⚠️ As of 2020-12-18, a **StarDict** `dict-$LOCALE-$LOCALE.zip` file is available on the release page.

---

## Setup

```shell
python -m pip install marisa_trie
git clone https://github.com/pettarin/penelope.git
cd penelope
```

## Conversion

The conversion (for the FR dictionary) is as easy as:
```shell
export LOCALE=fr
wget "https://github.com/BoboTiG/ebook-reader-dict/releases/download/${LOCALE}/dicthtml-${LOCALE}.zip"
python -m penelope -i "dicthtml-${LOCALE}.zip" -j kobo \
    -o "dict-${LOCALE}.zip" -p stardict \
    -f "${LOCALE}" -t "${LOCALE}" \
    --website https://github.com/BoboTiG/ebook-reader-dict \
    --license MIT \
    --email "" \
    --description "Dictionary ${LOCALE}" \
    --sd-no-dictzip
```
And find the `dict-fr.zip` file. Just change the `LOCALE` to generate another language.