# Levy's dictionaries – digital edition

<p align="center">
  <img src="portraits/levy.jpg" alt="Jacob Levy" title="Jacob Levy" height="180">
  <br>
  <sub>Jacob Levy</sub>
</p>

**English** · [Deutsch](README.de.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24465108.svg)](https://doi.org/10.5281/zenodo.24465108)

Jacob Levy's two dictionaries of post-biblical Hebrew and Aramaic, transcribed from the printed volumes, as structured data and as a ready-to-use DSL dictionary:

| Work | Entries | Headwords | Linked references | Explained abbreviations |
| --- | ---: | ---: | ---: | ---: |
| *Neuhebräisches und chaldäisches Wörterbuch über die Talmudim und Midraschim*, vols. 1–4, 2nd edition, Berlin and Vienna 1924, with the supplements of H. L. Fleischer and L. Goldschmidt | 19,503 | 23,362 | 52,495 | 120,075 |
| *Chaldäisches Wörterbuch über die Targumim und einen großen Theil des rabbinischen Schriftthums*, vols. 1–2 | 7,232 | 8,682 | 38,605 | 63,018 |

The data were prepared for the free desktop library [Safran](https://github.com/mitkin89/Safran), where both dictionaries are searchable offline, linked to the texts they cite and to word cards for the Targumim.

## Contents

| Folder | Content |
| --- | --- |
| `data/<work>.json` | `{"title", "entries": [{"heads": [...], "html": "...", "text": "..."}]}` – headwords (unpointed; every spelling variant its own headword), the article as HTML, and as plain text |
| `dsl/<work>.dsl` | the same as an ABBYY Lingvo DSL dictionary (UTF-8 with BOM) for GoldenDict, Safran and other dictionary programs |
| `abbreviations/<work>.json` | Levy's lists of abbreviations, used for the explanations in the HTML |

### HTML markup

- `<div class="dl" style="margin-left:Nem">` – one paragraph of the article, indented as printed.
- `<b>`, `<i>` – bold and italic as printed (the pointed headword is bold).
- `<abbr class="gab" data-t="…">m.</abbr>` – an abbreviation with its expansion.
- `<a class="dsrc" data-sref="Genesis 20:5">20, 5</a>` – a reference to the Bible, Mishnah, Talmud Bavli or Yerushalmi, Midrash, resolved to a [Sefaria](https://www.sefaria.org)-style reference (book chapter:verse, tractate folio; Yerushalmi as chapter:halakhah:segment in Guggenheimer's numbering).
- Supplements (*Nachträge*) by Fleischer, and the unsigned ones by Goldschmidt, stand at the end of the entry they belong to.

## Method and reliability

- The pages were transcribed with Claude (Anthropic, 2026) from page images in eScriptorium and assembled into entries; abbreviations and references were marked by script. Supplements printed elsewhere in the volumes were moved to their entries.
- This is a working transcription, **not a critical edition**; it has not been proofread completely against the print. Please report errors as an issue, with headword and, if possible, the page of the print.

## Changes in 1.3.0 (2026-12-01)

- *Chaldäisches Wörterbuch*: references now point to the Targum quoted instead of the Hebrew Bible text (30,594 references). Pentateuch: Onkelos (7,347), for Levy's „J.“ and „J. I“ Pseudo-Jonathan (3,602), for „J. II“ the Fragment Targum (Targum Jerusalem, 772); Prophets: Targum Jonathan (9,052); Writings: the Targum of the book (8,139), for „Esth. II“ Targum Sheni (523); Chronicles: the Targum of Chronicles (1,159). Daniel, Ezra and Nehemiah, and references after „hbr.“ or „zu …“, still point to the Bible.
- *Wörterbuch über die Talmudim und Midraschim*: Yalkut references by folio and column („Jalk. zu Ps. 105, 123ᵇ“) were linked as a verse; now only the chapter is linked (4 references).
- *Wörterbuch über die Talmudim und Midraschim*: all 376 Yalkut references by folio and column of the Venice 1566 edition („Jalk. I, 195ᵃ“) are linked to the remez. The folio/column → remez concordance was built by reading the column starts in the Venice print (BSB scans) and matching them, together with Levy's quotations, against the Yalkut text.
- *Chaldäisches Wörterbuch*: 10 more Yalkut references by remez linked.

## Changes in 1.2.0 (2026-12-01)

- Mishnah references without a preceding “M” („Aboth 1, 13“, „Ohol. III, 5“) are now linked: 440 in the *Wörterbuch über die Talmudim und Midraschim*, 55 in the *Chaldäisches Wörterbuch*. Only passages that exist in the Mishnah; after „j.“, „Tos.“, „b.“ or a midrash title nothing is linked as Mishnah.
- Yalkut Shimoni by remez („Jalk. II § 302“) is linked (23); Levy's references by folio and column („Jalk. I, 195ᵃ“) are linked to the remez via a concordance with the Venice 1566 edition (376).

## Changes in 1.1.0 (2026-11-30)

- Yerushalmi references with folio and column of the Krotoschin edition („j. Ber. II, 4ᵈ“) now point to the exact passage in Guggenheimer's numbering (chapter:halakhah:segment, the start of the column), using the Venice/Krotoschin concordance from Sefaria; 9,764 references in the Talmud/Midrash dictionary, before only to the chapter.
- New links: Sifre by piska (194, e.g. „Sifre Haasinu § 308“ → Sifrei Devarim 308) and Midrash Tehillim by psalm (193).

## License

- Levy's dictionaries, Fleischer's and Goldschmidt's supplements are in the **public domain** (Levy †1878, Fleischer †1888, Goldschmidt †1950).
- The transcription, the structured data, the DSL files and the abbreviation lists: **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. See [LICENSE.md](LICENSE.md).

## Citation

See [CITATION.cff](CITATION.cff). Each release is archived on Zenodo with its own DOI.

> Itkin, Igor Mendel (ed.). *Levy's dictionaries – digital edition*. Version 1.3.0, 2026. Zenodo. https://doi.org/10.5281/zenodo.24465108
