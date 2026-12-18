<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-1d40bc?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

Ce dépôt recense les identifiants Who's On First que les forks `mailwoman` des dépôts
[whosonfirst-data](https://github.com/whosonfirst-data) ne contiennent plus, ainsi que l'identifiant
qui a remplacé chacun d'eux.

Who's On First ne supprime jamais un enregistrement une fois qu'il est créé. Les dépôts amont conservent
chaque enregistrement remplacé et obsolète et constituent l'historique complet. Les forks `mailwoman`
retirent deux types d'enregistrements pour limiter la taille des clones :

- Un enregistrement **remplacé** (*superseded*), dont le champ `wof:superseded_by` liste les enregistrements
  qui l'ont remplacé.
- Un enregistrement **obsolète** (*deprecated*) sans successeur, dont `edtf:deprecated` est renseigné et
  `wof:superseded_by` est vide.

## Organisation

Chaque identifiant retiré correspond à un fichier. Son chemin suit l'organisation de Who's On First, avec
l'identifiant découpé en groupes de trois chiffres, et le nom du fichier est l'identifiant sans extension :

```
data/101/846/037/101846037
```

Le fichier contient l'identifiant de chaque successeur, un par ligne, chacun suivi d'un saut de ligne :

```
101792059
```

Un fichier vide signale un identifiant rendu obsolète sans successeur.

Un successeur peut lui-même figurer ici s'il a été remplacé par la suite. Suivez la chaîne jusqu'à un
identifiant qui n'a pas de fichier.

## Source

Chaque identifiant a été lu depuis l'enregistrement supprimé par le commit de nettoyage du fork :
`wof:superseded_by` pour un enregistrement remplacé, et `edtf:deprecated` avec un champ `wof:superseded_by`
vide pour un enregistrement obsolète. Les commits de suppression sont intitulés « Remove superseded records »
et « Remove deprecated records without a successor » sur la branche par défaut de chaque fork.

## Licence

Les identifiants et leurs relations de succession proviennent de Who's On First, publié sous les licences
énumérées sur <https://whosonfirst.org/docs/licenses/>.
