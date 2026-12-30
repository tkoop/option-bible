[bible.trth.app](https://bible.trth.app)

### Berean Bible

This project endevours to be a Bible reader for the Berean Bible, as a PWA.

The content of this Bible comes from https://berean.bible/downloads.htm 

This project is not associated with the creators of the Berean Bible.


## To Make It

Download the Berean Study Bible from https://berean.bible/downloads.htm as an epub file.  (This has already been done for you and lives in the root directory as brb.docx)  Rename it to .zip and unzip it.  (This also has been done for you and lives in the root directory as /brb)

Run this command to parse the chapter html files into individual chapter files that will be put into public/translations/bsb.

```
npm run compile
```

You don't actually have to do this either, because this has also been done for you.

## To Use It

The first time, you'll need to run this. (It installs the simple server.)
```
npm ci
```

After that, run this to get a simple web server going:
```
npm run serve
```

Then point your web browser to http://localhost:8000, which will serve out the /public directory.

## Word Study Data (optional)

The app's word study popup is backed by the Berean interlinear tables, which
are built by a separate set of scripts. Their input is
`resources/bsb_tables.tsv`, a **downloaded file, not a generated one** - the
"BSB Translation Tables - tsv" from
https://berean.bible/downloads.htm (https://bereanbible.com/bsb_tables.tsv).
It is 754,647 rows of 23 columns, one row per English word, with
transliteration, parsing codes, Strong's numbers and the original text.

The same download page also offers the same tables as an xlsx, which is what
`bsb_tables.xlsx` was. No script ever read it, so it has been removed from the
repository.

To rebuild the derived data:

```
node scripts/count-you.mjs resources/bsb_you_counts.tsv   # you/your singular vs plural, per verse
node scripts/build-plurals.mjs                            # -> pluralYous.mjs, used by compile.mjs
node tools/buildWordData.mjs                              # -> public/wordData/*.json, the word study popup
node tools/buildLexicon.mjs                               # -> public/lexicon/*.json, the word study page (run after buildWordData)
```

All four outputs are committed, so you only need to run these if you change the
scripts or pick up a newer copy of the tables. They currently regenerate
byte-for-byte identically from the committed `resources/bsb_tables.tsv`.

`tools/buildLexicon.mjs` also reads two more downloads:
`resources/strongs-hebrew-dictionary.js` and
`resources/strongs-greek-dictionary.js`, from
[openscriptures/strongs](https://github.com/openscriptures/strongs). They are
Strong's Dictionaries of Hebrew and Greek, which is where the word study pages
get their definitions, lemmas and pronunciations. The BSB tables hold no
dictionary, so every other number on those pages is counted out of the BSB's own
use of the word.

## Plan reminders

A reading plan subscription can be reminded daily, at a time the reader picks,
by a notification saying the plan's name and what is read that day. The
notification is sent by a small PHP server in `server/`, which Apache runs
directly - there is no separate service and the deploy script is unchanged.

To run it:

```
npm run pushfixtures   # once, and again after any change to plans.js
npm test               # the server tests and the browser tests
```

On the server it needs:

- a vhost that runs PHP (`server/probe.php` checks this)
- a writable `/var/lib/yourcustombible/`, where the VAPID key pair and the
  database are created
- one cron entry: `* * * * * /usr/bin/php /var/www/bible.timkoop.com/server/send.php`

`AGENTS.md` has the section "Plan reminders" covering how it works and why the
schedule arithmetic is ported rather than shared.

## License

+ The code is licensed under the MIT license (see `LICENSE`).
+ For the content license, see https://berean.bible/licensing.htm
+ The word study pages also quote Strong's Dictionaries of Hebrew and Greek
  (James Strong, 1890 Greek and 1894 Hebrew) as published by Open Scriptures
  under CC-BY-SA: https://github.com/openscriptures/strongs
