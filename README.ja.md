<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-active.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
