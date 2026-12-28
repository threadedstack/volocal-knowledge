# volocal-knowledge

Offline knowledge packs for the [Volocal](https://github.com/threadedstack/volocal) iPhone app. Each pack is one SQLite file (`<id>.vkp`) of passages from English Wikipedia articles, with a search vector for every passage and every article. The app reads `packs.json` to list the packs and downloads the files from the release assets.

## Packs

The articles come from Wikipedia's Vital Articles lists: **General** is level 3 (999 articles); the 11 topic packs are the 11 sections of level 4, without the articles already in General. `articles/<id>.txt` lists the article titles of each pack, and every article row inside a pack keeps its source link and revision id.

## Licence and credit

The text is from English Wikipedia, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). It was changed: headings and reference sections were removed, the text was split into passages of 20 to 55 words, and search vectors were added. Each article's source link and revision are stored with it. These packs are shared under the same licence, CC BY-SA 4.0. Authors of an article are listed in its page history on Wikipedia.

## Build

`scripts/knowledge/build-pack.py` in the Volocal repository builds and checks the packs.
