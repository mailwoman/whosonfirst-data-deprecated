<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-active.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
