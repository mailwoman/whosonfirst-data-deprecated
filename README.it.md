<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-1d40bc?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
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
