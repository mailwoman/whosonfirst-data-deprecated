<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-1d40bc?style=flat-square" alt="Español"></a>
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
