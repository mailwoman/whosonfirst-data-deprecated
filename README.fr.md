<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-active.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
