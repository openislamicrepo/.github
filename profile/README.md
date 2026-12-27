<p align="center">
  <a href="https://openislamicrepo.com"><img src="banner.png" alt="Open Islamic Repo: 7,587 works of Islamic scholarship in full text, on a shelf of leather-bound books"></a>
</p>

Open Islamic Repo brings together works of Islamic scholarship that are scattered over many archives: Quranic sciences, tafsir, hadith, law, history, language, philosophy and science. Every work has a permanent ID, and every text names its source, its edition and its licence.

**[Browse the collection at openislamicrepo.com](https://openislamicrepo.com)**, in 20 languages.

| Repository | What it holds |
| --- | --- |
| [openislamicrepo](https://github.com/openislamicrepo/openislamicrepo) | The catalog and the full texts: 7,587 works in 12,090 editions |
| [isrepo](https://github.com/openislamicrepo/isrepo) | The Rust core and the `isr` command: search, download and convert to txt, md, json or csv |

### Try it

Install `isr` with any one of these:

```text
pip install isrepo
npm install -g isrepo-js
cargo install isrepo
```

Then get the newest catalog, find a work and save it as plain text:

```text
isr update
isr search muwatta
isr export 0179-malik-ibn-anas-al-muwatta -f txt
```

### Take part

Found a mistake in a title, a date or a text, or know an edition we should add? Open an issue in [openislamicrepo](https://github.com/openislamicrepo/openislamicrepo/issues) or write to info@openislamicrepo.com.

The texts come from [OpenITI](https://openiti.org) and may be shared for non-commercial use under CC BY-NC-SA 4.0. The catalog is CC BY 4.0 and the code is MIT.
