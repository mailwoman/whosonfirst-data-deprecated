<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-1d40bc?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-data-deprecated

이 저장소는 [whosonfirst-data](https://github.com/whosonfirst-data) 저장소의 `mailwoman` 포크에서
더 이상 보관하지 않는 Who's On First ID와 각 ID를 대체한 ID를 나열합니다.

Who's On First는 한 번 발급된 레코드를 삭제하지 않습니다. 업스트림 저장소는 대체되거나 폐기된 모든
레코드를 그대로 보관하며 전체 이력을 유지합니다. `mailwoman` 포크는 클론 크기를 작게 유지하기 위해
두 종류의 레코드를 제거합니다.

- **대체된(superseded)** 레코드: `wof:superseded_by`에 이를 대체한 레코드가 나열되어 있는 경우.
- 후속 레코드가 없는 **폐기된(deprecated)** 레코드: `edtf:deprecated`가 설정되어 있고
  `wof:superseded_by`가 비어 있는 경우.

## 구조

제거된 각 ID마다 파일이 하나씩 있습니다. 경로는 Who's On First 구조를 따라 ID를 세 자리 숫자 그룹으로
나누며, 파일 이름은 확장자가 없는 ID입니다.

```
data/101/846/037/101846037
```

파일에는 각 후속 ID가 한 줄에 하나씩, 줄바꿈과 함께 기록됩니다.

```
101792059
```

빈 파일은 후속 레코드 없이 폐기된 ID를 나타냅니다.

후속 ID 역시 나중에 대체되었다면 여기에 파일이 있을 수 있습니다. 파일이 없는 ID가 나올 때까지 체인을
따라가세요.

## 출처

각 ID는 포크의 제거 커밋이 삭제한 레코드에서 읽어 들였습니다. 대체된 레코드는 `wof:superseded_by`를,
폐기된 레코드는 `wof:superseded_by`가 비어 있는 `edtf:deprecated`를 기준으로 했습니다. 제거 커밋은 각
포크의 기본 브랜치에서 "Remove superseded records"와 "Remove deprecated records without a successor"라는
제목으로 기록되어 있습니다.

## 라이선스

ID와 그 후속 관계는 Who's On First에서 가져왔으며, <https://whosonfirst.org/docs/licenses/>에 나열된
라이선스에 따라 배포됩니다.
