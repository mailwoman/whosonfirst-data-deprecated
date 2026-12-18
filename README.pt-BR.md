<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-active.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
