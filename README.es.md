<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-active.svg" alt="Español"></a>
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

Este repositorio enumera los identificadores de Who's On First que los forks de `mailwoman` de los
repositorios [whosonfirst-data](https://github.com/whosonfirst-data) ya no conservan, junto con el
identificador que reemplazó a cada uno.

Who's On First nunca elimina un registro una vez emitido. Los repositorios originales conservan todos los
registros sustituidos y obsoletos y constituyen el historial completo. Los forks de `mailwoman` eliminan
dos tipos de registros para mantener reducidos los clones:

- Un registro **sustituido**, cuyo campo `wof:superseded_by` enumera los registros que lo reemplazaron.
- Un registro **obsoleto** sin sucesor, en el que `edtf:deprecated` está definido y `wof:superseded_by`
  está vacío.

## Estructura

Cada ID eliminado tiene un archivo. Su ruta sigue la estructura de Who's On First, con el ID dividido en
grupos de tres dígitos, y el nombre del archivo es el ID sin extensión:

```
data/101/846/037/101846037
```

El archivo contiene el ID de cada sucesor, uno por línea, cada uno seguido de un salto de línea:

```
101792059
```

Un archivo vacío indica un ID marcado como obsoleto sin sucesor.

Un sucesor puede aparecer también aquí si posteriormente fue sustituido. Sigue la cadena hasta encontrar
un ID sin archivo.

## Fuente

Cada ID se leyó del registro eliminado por el commit de depuración del fork: `wof:superseded_by` para un
registro sustituido, y `edtf:deprecated` con `wof:superseded_by` vacío para uno obsoleto. Los commits de
eliminación llevan por título "Remove superseded records" y "Remove deprecated records without a successor"
en la rama predeterminada de cada fork.

## Licencia

Los identificadores y sus relaciones de sucesión proceden de Who's On First, publicado bajo las licencias
indicadas en <https://whosonfirst.org/docs/licenses/>.
