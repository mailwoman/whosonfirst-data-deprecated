<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-1d40bc?style=flat-square" alt="Deutsch"></a>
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

Dieses Repository listet die Who's-On-First-IDs auf, die in den `mailwoman`-Forks der
[whosonfirst-data](https://github.com/whosonfirst-data)-Repositories nicht mehr enthalten sind, sowie die
ID, die jeweils an ihre Stelle getreten ist.

Who's On First entfernt einmal vergebene Datensätze niemals. Die Upstream-Repositories behalten jeden
ersetzten und veralteten Datensatz und bleiben die vollständige Historie. Die `mailwoman`-Forks entfernen
zwei Arten von Datensätzen, um die Klone klein zu halten:

- Einen **ersetzten** Datensatz, dessen `wof:superseded_by` die Datensätze auflistet, die ihn abgelöst haben.
- Einen **veralteten** Datensatz ohne Nachfolger, bei dem `edtf:deprecated` gesetzt und `wof:superseded_by`
  leer ist.

## Struktur

Jede entfernte ID hat genau eine Datei. Ihr Pfad folgt der Who's-On-First-Struktur, bei der die ID in
Dreiergruppen von Ziffern aufgeteilt wird, und der Dateiname ist die ID ohne Dateiendung:

```
data/101/846/037/101846037
```

Die Datei enthält die ID jedes Nachfolgers, eine pro Zeile, jeweils mit abschließendem Zeilenumbruch:

```
101792059
```

Eine leere Datei kennzeichnet eine ID, die ohne Nachfolger als veraltet markiert wurde.

Ein Nachfolger kann hier selbst ebenfalls vorkommen, wenn er später ersetzt wurde. Folgen Sie der Kette,
bis eine ID keine Datei mehr hat.

## Quelle

Jede ID wurde aus dem Datensatz gelesen, den der Lösch-Commit des jeweiligen Forks entfernt hat:
`wof:superseded_by` bei einem ersetzten Datensatz und `edtf:deprecated` mit leerem `wof:superseded_by`
bei einem veralteten Datensatz. Die Lösch-Commits tragen auf dem Standard-Branch jedes Forks die Titel
„Remove superseded records“ und „Remove deprecated records without a successor“.

## Lizenz

Die IDs und ihre Nachfolgebeziehungen stammen aus Who's On First, das unter den unter
<https://whosonfirst.org/docs/licenses/> aufgeführten Lizenzen veröffentlicht wird.
