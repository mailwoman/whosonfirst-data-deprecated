<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-active.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

Questo repository elenca gli ID di Who's On First che i fork `mailwoman` dei repository
[whosonfirst-data](https://github.com/whosonfirst-data) non contengono più e l'ID che ha sostituito
ciascuno di essi.

Who's On First non rimuove mai un record dopo averlo assegnato. I repository upstream conservano ogni
record sostituito e deprecato e rappresentano la cronologia completa. I fork `mailwoman` rimuovono due
tipi di record per mantenere i cloni leggeri:

- Un record **sostituito**, il cui campo `wof:superseded_by` elenca i record che lo hanno rimpiazzato.
- Un record **deprecato** senza successore, con `edtf:deprecated` impostato e `wof:superseded_by` vuoto.

## Struttura

Ogni ID rimosso ha un file dedicato. Il percorso segue la struttura di Who's On First, con l'ID suddiviso
in gruppi di tre cifre, e il nome del file è l'ID privo di estensione:

```
data/101/846/037/101846037
```

Il file contiene l'ID di ciascun successore, uno per riga, ciascuno terminato da un'andata a capo:

```
101792059
```

Un file vuoto contrassegna un ID deprecato senza successore.

Un successore può comparire a sua volta qui se è stato sostituito successivamente. Segui la catena fino a
trovare un ID privo di file.

## Fonte

Ogni ID è stato letto dal record eliminato dal commit di rimozione del fork: `wof:superseded_by` per un
record sostituito e `edtf:deprecated` con `wof:superseded_by` vuoto per uno deprecato. I commit di
rimozione sono intitolati "Remove superseded records" e "Remove deprecated records without a successor"
sul branch predefinito di ciascun fork.

## Licenza

Gli ID e le relative relazioni di successione provengono da Who's On First, pubblicato secondo le licenze
elencate su <https://whosonfirst.org/docs/licenses/>.
