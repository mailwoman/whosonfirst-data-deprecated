<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-1d40bc?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

This repository lists the Who's On First IDs that the `mailwoman` forks of the
[whosonfirst-data](https://github.com/whosonfirst-data) repositories no longer carry, and the ID that
replaced each one.

Who's On First never removes a record once it is minted. The upstream repositories keep every superseded and
deprecated record, and they remain the complete history. The `mailwoman` forks remove two kinds of record to
keep the clones small:

- A **superseded** record, whose `wof:superseded_by` lists the records that replaced it.
- A **deprecated** record with no successor, whose `edtf:deprecated` is set and whose `wof:superseded_by` is
  empty.

## Layout

Each removed ID has one file. Its path follows the Who's On First layout, the ID split into groups of three
digits, and the file name is the ID without an extension:

```
data/101/846/037/101846037
```

The file holds the ID of each successor, one per line, each followed by a newline:

```
101792059
```

An empty file marks an ID that was deprecated without a successor.

A successor may itself appear here when it was later superseded. Follow the chain until an ID has no file.

## Source

Each ID was read from the record that the fork's removal commit deleted: `wof:superseded_by` for a superseded
record, and `edtf:deprecated` with an empty `wof:superseded_by` for a deprecated one. The removal commits are
titled "Remove superseded records" and "Remove deprecated records without a successor" on each fork's default
branch.

## License

The IDs and their successor relationships come from Who's On First, which is published under the licenses
listed at <https://whosonfirst.org/docs/licenses/>.
