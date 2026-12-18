<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

本儲存庫列出了 `mailwoman` 對 [whosonfirst-data](https://github.com/whosonfirst-data) 儲存庫的
分支不再收錄的 Who's On First ID，以及取代各筆紀錄的新 ID。

Who's On First 一旦建立紀錄就永不移除。上游儲存庫保留所有已取代與已棄用的紀錄，仍是完整的歷史紀錄。
為了縮小複製體積，`mailwoman` 分支移除了兩類紀錄：

- **已取代**（superseded）紀錄，其 `wof:superseded_by` 列出了取代它的紀錄。
- 無後繼者的**已棄用**（deprecated）紀錄，其 `edtf:deprecated` 已設定且 `wof:superseded_by` 為空。

## 目錄架構

每個被移除的 ID 對應一個檔案。其路徑沿用 Who's On First 的目錄架構，將 ID 按每三位數字分段，
檔名為不含副檔名的 ID：

```
data/101/846/037/101846037
```

檔案內容為每個後繼者的 ID，每行一個，每行末尾附帶換行字元：

```
101792059
```

空檔案代表該 ID 已棄用且沒有後繼者。

如果後繼者日後也被取代，它本身也可能出現在此儲存庫中。請沿鏈追蹤，直到某個 ID 沒有對應檔案為止。

## 來源

每個 ID 皆從對應分支清理提交所刪除的紀錄中讀取：已取代紀錄取自 `wof:superseded_by`，已棄用紀錄取自
`edtf:deprecated` 且 `wof:superseded_by` 為空的紀錄。各分支預設分支上的清理提交標題分別為
"Remove superseded records" 與 "Remove deprecated records without a successor"。

## 授權條款

這些 ID 及其後繼關係來自 Who's On First，依據 <https://whosonfirst.org/docs/licenses/> 所列授權條款發布。
