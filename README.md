# KJV Word Explorer

A King James Bible reader in which every English word can be studied against the Hebrew, Aramaic or Greek behind it. All text, links and definitions come from cited open datasets. Nothing is generated. Where the data cannot say something for a particular verse, the app says so instead of guessing.

It is a static site with no runtime dependencies. Personal study data stays in the browser on the device.

## Run it

```bash
npm run dev
```

Open http://localhost:3000. Node 20 or newer. No `npm install` is needed.

## What it does

**Reading**
- All 66 books, 1,189 chapters and 31,102 verses, grouped by Old and New Testament.
- Book and chapter selectors, a book and chapter browser, previous and next chapter (across books), and the left and right arrow keys.
- Words supplied by the KJV translators are in italics, LORD is in small capitals, and Psalm titles and the Psalm 119 acrostic headings are shown as printed.
- Optional interlinear line under each verse with the Hebrew or Greek words and word-for-word glosses.
- Adjustable text size, light and dark themes, print styles.
- Links to a chapter or verse: `#/John/3` or `#/John/3/16`.

**Word study** (hover on desktop, click or tap anywhere)
- English word or phrase, the original word as it appears in the verse, original script, transliteration, Strong's number, language (Hebrew, Aramaic or Greek), part of speech.
- Grammar for this occurrence, spelled out (for example "Verb · Qal · Perfect · Third · Masculine · Singular").
- Three separate sections:
  - **Lexical meaning:** what the word generally means, with all senses STEPBible distinguishes.
  - **Contextual meaning:** the sense STEPBible assigns in this verse, plus the word-for-word gloss.
  - **Theological interpretation:** stated as not provided.
- Other KJV renderings of the same original word, with counts. These take the place of synonyms; see "Limits".
- Root and derived words, pronunciation, number of occurrences, and every verse where the word occurs.
- A status line for every link. It shows whether the match to the original word is verified for this verse, and warns when it is not.

**Study tools** (saved on this device)
- Search by words (with `*` for word beginnings), "exact phrase", reference or passage range (`Romans 8:28-39`), or Strong's number (`H7225`), across the whole Bible, one testament or one book.
- Bookmarks, highlights in five colours or any custom colour, notes on verses, reading history.
- Copy a verse with its reference; share a verse with a link.
- Reading plans: whole Bible in a year, New Testament in 90 days, Gospels in 30 days, Psalms and Proverbs in 60 days.
- Saved word studies and named collections of verses and studies.
- Verse comparison: verses side by side with their original text.
- Cross references for every verse.
- Searchable Bible dictionary (Easton's, 1897) and Hebrew and Greek dictionary.
- Backup export and import, and a button to delete all personal data.

On narrow screens, the book list and tools open as a drawer, and the word study opens as a bottom sheet.

## Data sources and licences

| Data | Source | Licence | Attribution |
|---|---|---|---|
| KJV text and English-to-Strong's links | CrossWire KJV module 3.1, commit `d490be7` | CrossWire grants use "for any purpose"; the module config lists GPL. The KJV text is public domain outside the UK. | CrossWire Bible Society |
| Hebrew and Greek text, grammar, senses, lexicons, grammar codes | STEPBible Data (TAHOT, TAGNT, TBESH, TBESG, TEHMC, TEGMC), commit `5de0a47` | CC BY 4.0 | "STEP Bible" linked to www.STEPBible.org |
| Derivations, roots, pronunciation | Strong's dictionaries, Open Scriptures digital edition, commit `0acd2f2` | CC BY-SA | Open Scriptures. Used only in `public/data/strongs/`, and those files carry the same licence. |
| Cross references | OpenBible.info | CC BY | OpenBible.info |
| Bible dictionary | Easton's Bible Dictionary (1897), CCEL edition | Public domain | |

Every page carries a short credit line in its footer, and the About page lists the full details. Keep both if you publish the site.

How these sources were chosen and checked is in `docs/stage1-data-sources.md`.

## Text corrections

The KJV text is CrossWire's, unchanged except for 98 corrections in `data-src/corrections.json`. Each correction names the KJV copies that support it:
- **3 words:** Genesis 25:4 "Abidah", Joshua 19:2 "or Sheba", 1 Corinthians 4:15 "instructers".
- **95 æ spellings:** ones CrossWire had changed to "e" (Cæsar, Judæa), each supported by at least two other copies.

The build stops if a correction no longer matches the source. Corrected words have a wavy underline in the reader, and the app lists them on its corrections page. None has been checked against a scan of a printed 1769 edition.

## How words are linked

CrossWire links English words or phrases to Strong's numbers ("In the beginning" → H7225). The build then matches each number to a word in STEPBible's Hebrew or Greek text of the same verse, and records how certain the match is:

| Status | Meaning | Old Testament | New Testament |
|---|---|---|---|
| u | Exactly one matching word in the verse | 186,018 (81.1%) | 110,013 (79.5%) |
| l | The same word occurs more than once in the verse (same sense) | 38,411 (16.8%) | 22,424 (16.2%) |
| g | Several different words; STEPBible's English gloss picks one | 777 (0.3%) | 23 |
| a | Several different words; not resolved | 1,583 (0.7%) | 58 |
| n | No matching word in STEPBible's text of the verse | 2,477 (1.1%) | 5,786 (4.2%) |

How each status is shown:
- **"a" and "n":** the word study shows dictionary information only, with a note saying the verse-specific form is not verified.
- **New Testament grammar:** this always comes from CrossWire's own Robinson parsing of the Textus Receptus, so it is available for every linked Greek word.
- **Numbering differences:** eight verses have no STEPBible words under the KJV verse number, because verse numbering differs between traditions (John 7:53, Romans 16:25–27, 2 Corinthians 13:13–14, Philippians 1:16–17). Those verses show dictionary data only.

**Coverage:**

| | Old Testament | New Testament |
|---|---|---|
| English words inside a link | 93.4% | 97.5% |
| Supplied (italic) words | 3.7% | 2.3% |
| Neither | 2.9% | 0.2% |

The unlinked words are mostly small words that translate part of a neighbouring Hebrew or Greek word. They can still be clicked, and the panel explains why there is no link.

## Limits

- **English synonyms:** no openly licensed synonym list for Bible words exists. The app shows the other English words the KJV uses for the same original word instead, labelled as such.
- **Contextual explanation:** given only as the sense STEPBible records for the verse. There is no prose commentary.
- **Theological interpretation:** not provided.
- **Translations:** only the KJV. The text lives in `public/data/text/KJV/` and is keyed by verse ids ("Gen.1.1") that other translations can share.
- **AI study assistant:** left out at your request.

## Project layout

```
public/                      the site, deployed as is
  index.html, styles.css
  js/                        ES modules, no build step
    main.js                  start-up, routing, layout
    reader.js                chapter view, word interaction, verse menu
    study.js                 word study panel and hover preview
    views.js                 search, dictionaries, comparison, plans, collections, about
    library.js               left panel: books, personal library, tools
    actions.js               bookmark, highlight, note, copy, share, collections
    store.js                 personal data in localStorage, backup and import
    data.js                  data loading and reference parsing
  data/                      built by scripts/build-data.mjs
    manifest.json            books, verse counts, sources, statistics
    text/KJV/<book>.json     chapters and verses: tokens, links to Strong's numbers, original-language words
    lexicon/                 STEPBible entries by number, KJV renderings and counts
    strongs/                 derivations and roots (CC BY-SA)
    concordance/             verses for each Strong's number
    xref/                    cross references by book
    dictionary/              Easton's entries
    grammar.json             grammar code descriptions
    search.json              plain verse text for search
    corrections.json
data-src/corrections.json    reviewed text corrections
scripts/
  build-data.mjs             downloads pinned sources and builds public/data
  check.mjs                  data checks
  serve.mjs                  local server
  lib/                       parsers and alignment
tests/ui_test.py             browser tests
tools/verification/          scripts behind the data-source report
docs/                        data-source report and text comparison
```

## Rebuild the data

```bash
NODE_USE_ENV_PROXY=1 npm run build:data   # the variable is only needed behind a proxy
npm run check
```

`build:data` downloads the pinned sources into `.cache/sources/` (about 150 MB) and writes `public/data/` (about 84 MB; the whole site is 649 files). It stops on any of these:
- totals that are not 66 books, 1,189 chapters and 31,102 verses
- a correction that no longer matches the source
- a missing chapter

`check` verifies:
- the structure and link integrity
- known verses, including the ones the previous data cut short
- the corrections
- the mapping of "love" to H157, G25 and G5368 in different verses
- Aramaic marking
- grammar coverage
- that cross-reference and dictionary links point to real verses
- that the site stays under Cloudflare's drag-and-drop limits (1,000 files, 25 MiB per file)

When `.cache/sources` is present, it also confirms that every verse matches the CrossWire source exactly, apart from the published corrections.

## Tests

```bash
npm run dev                 # in one terminal
npm run test:ui             # needs Python, Playwright and Chromium
```

The suite has 55 checks covering:
- the reader, hover and click word study, and the verse menu
- persistence, navigation, every kind of search, and both dictionaries
- comparison, plans, collections, backup, and display settings
- a phone-sized screen with touch
- the error and retry path when data fails to load

## Deploy

**Cloudflare Pages, drag and drop (free, no terminal, no GitHub)**
1. Zip the contents of the `public` folder, so that `index.html` is at the top level of the zip.
2. In the Cloudflare dashboard: **Workers & Pages > Create**, follow "Looking to deploy Pages?", choose **Upload assets**, give the project a name, and drop the zip in.
3. To update the site later, open the project and upload a new zip as a new deployment.

A project connected to GitHub cannot take drag-and-drop uploads, so use a new project for this route.

**Cloudflare Pages from GitHub**
Connect the repository with no build command and `public` as the output directory.

On a slow or unreliable connection, large Git pushes can time out. On Windows, run `upload-to-github.bat` from the project folder instead: it uploads the app, then each data file separately, retries failed uploads, and continues where it stopped if run again. Edit the `REPO` line at the top of the script if your repository has a different address.

**Vercel**
`vercel.json` serves `public/` and runs `npm run check` as the build. Vercel's free Hobby plan is for non-commercial use only.
