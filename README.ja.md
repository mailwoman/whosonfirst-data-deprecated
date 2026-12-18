<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-1d40bc?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

このリポジトリは、[whosonfirst-data](https://github.com/whosonfirst-data) リポジトリの `mailwoman`
フォークに含まれなくなった Who's On First ID と、それぞれを置き換えた後継 ID の一覧を保持します。

Who's On First は一度発行したレコードを削除しません。上流リポジトリは置き換え済み・廃止済みのレコードを
すべて保持しており、引き続き完全な履歴となります。`mailwoman` フォークはクローンサイズを小さく保つため、
次の 2 種類のレコードを削除しています。

- **置き換え済み（superseded）**レコード: `wof:superseded_by` にそれを置き換えたレコードが列挙されているもの。
- 後継のない**廃止済み（deprecated）**レコード: `edtf:deprecated` が設定され、`wof:superseded_by` が空のもの。

## レイアウト

削除された各 ID につき 1 つのファイルがあります。パスは Who's On First のレイアウトに従い、ID を 3 桁ずつの
グループに分割し、ファイル名は拡張子なしの ID です。

```
data/101/846/037/101846037
```

ファイルには各後継の ID が 1 行に 1 つずつ、末尾に改行付きで記されます。

```
101792059
```

空のファイルは、後継なしで廃止された ID を表します。

後継 ID 自体ものちに置き換えられた場合は、ここにファイルが存在することがあります。ファイルが存在しない
ID に到達するまで連鎖をたどってください。

## 出典

各 ID は、フォークの削除コミットで除去されたレコードから読み取ったものです。置き換え済みレコードには
`wof:superseded_by`、廃止済みレコードには `wof:superseded_by` が空の `edtf:deprecated` を参照しています。
削除コミットは各フォークのデフォルトブランチ上で「Remove superseded records」および
「Remove deprecated records without a successor」というタイトルになっています。

## ライセンス

ID とその後継関係は Who's On First に由来し、<https://whosonfirst.org/docs/licenses/> に記載された
ライセンスのもとで公開されています。
