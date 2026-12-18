<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-1d40bc?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

Este repositório lista os IDs do Who's On First que os forks `mailwoman` dos repositórios
[whosonfirst-data](https://github.com/whosonfirst-data) não mantêm mais, junto com o ID que substituiu
cada um deles.

O Who's On First nunca remove um registro depois que ele é criado. Os repositórios originais mantêm cada
registro substituído e descontinuado e continuam sendo o histórico completo. Os forks `mailwoman` removem
dois tipos de registro para manter os clones pequenos:

- Um registro **substituído**, cujo campo `wof:superseded_by` lista os registros que o substituíram.
- Um registro **descontinuado** sem sucessor, no qual `edtf:deprecated` está preenchido e
  `wof:superseded_by` está vazio.

## Estrutura

Cada ID removido possui um arquivo. O caminho segue a estrutura do Who's On First, com o ID dividido em
grupos de três dígitos, e o nome do arquivo é o ID sem extensão:

```
data/101/846/037/101846037
```

O arquivo guarda o ID de cada sucessor, um por linha, cada um seguido por uma quebra de linha:

```
101792059
```

Um arquivo vazio marca um ID que foi descontinuado sem sucessor.

Um sucessor pode aparecer aqui também caso tenha sido substituído posteriormente. Siga a cadeia até
encontrar um ID sem arquivo.

## Origem

Cada ID foi lido do registro apagado pelo commit de remoção do fork: `wof:superseded_by` para um registro
substituído e `edtf:deprecated` com `wof:superseded_by` vazio para um descontinuado. Os commits de remoção
têm os títulos "Remove superseded records" e "Remove deprecated records without a successor" no branch
padrão de cada fork.

## Licença

Os IDs e suas relações de sucessão vêm do Who's On First, publicado sob as licenças listadas em
<https://whosonfirst.org/docs/licenses/>.
