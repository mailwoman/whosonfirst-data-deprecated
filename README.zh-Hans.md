<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-active.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

本仓库列出了 `mailwoman` 对 [whosonfirst-data](https://github.com/whosonfirst-data) 仓库的
分支不再包含的 Who's On First ID，以及替代各条记录的新 ID。

Who's On First 一旦铸造记录就永不删除。上游仓库保留所有已取代和已弃用的记录，仍是完整的历史记录。
为了减小克隆体积，`mailwoman` 分支移除了两类记录：

- **已取代**（superseded）记录，其 `wof:superseded_by` 列出了取代它的记录。
- 无后继者的**已弃用**（deprecated）记录，其 `edtf:deprecated` 已设置且 `wof:superseded_by` 为空。

## 目录结构

每个被移除的 ID 对应一个文件。其路径沿用 Who's On First 的目录布局，将 ID 按每三位数字分段，
文件名为不带扩展名的 ID：

```
data/101/846/037/101846037
```

文件内容为每个后继者的 ID，每行一个，每行末尾带换行符：

```
101792059
```

空文件表示该 ID 已弃用且没有后继者。

如果后继者后来也被取代，它本身也可能出现在此仓库中。请沿链追踪，直到某个 ID 没有对应文件为止。

## 来源

每个 ID 均从对应分支清理提交所删除的记录中读取：已取代记录取自 `wof:superseded_by`，已弃用记录取自
`edtf:deprecated` 且 `wof:superseded_by` 为空的记录。各分支默认分支上的清理提交标题分别为
"Remove superseded records" 和 "Remove deprecated records without a successor"。

## 许可证

这些 ID 及其后继关系来自 Who's On First，依据 <https://whosonfirst.org/docs/licenses/> 所列许可证发布。
