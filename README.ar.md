<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-1d40bc?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

<div dir="rtl">

# whosonfirst-data-deprecated

يسرد هذا المستودع معرّفات Who's On First التي لم تعد تفريعات `mailwoman` لمستودعات
[whosonfirst-data](https://github.com/whosonfirst-data) تحتوي عليها، إلى جانب المعرّف الذي حلّ محل
كلٍّ منها.

لا يزيل Who's On First أي سجل بعد إصداره. تحتفظ المستودعات الأصلية بكل سجل مستبدَل ومُهمَل وتظل
السجل التاريخي الكامل. تزيل تفريعات `mailwoman` نوعين من السجلات للحفاظ على صِغر حجم النسخ المستنسَخة:

- سجل **مستبدَل** (superseded)، يدرج حقله `wof:superseded_by` السجلات التي حلّت محله.
- سجل **مُهمَل** (deprecated) بلا خلف، يكون فيه `edtf:deprecated` محدَّداً وحقل `wof:superseded_by`
  فارغاً.

## البنية

لكل معرّف مُزال ملف واحد. يتبع مساره بنية Who's On First بتقسيم المعرّف إلى مجموعات من ثلاثة أرقام،
ويكون اسم الملف هو المعرّف بلا امتداد:

```
data/101/846/037/101846037
```

يحتوي الملف على معرّف كل خلف، واحداً في كل سطر، متبوعاً بسطر جديد:

```
101792059
```

يشير الملف الفارغ إلى معرّف أُهمِل دون خلف.

قد يظهر الخلف نفسه هنا أيضاً إذا استُبدِل لاحقاً. تتبَّع السلسلة حتى تصل إلى معرّف ليس له ملف.

## المصدر

قُرئ كل معرّف من السجل الذي حذفه التزام الإزالة في التفريعة: `wof:superseded_by` للسجل المستبدَل،
و`edtf:deprecated` مع حقل `wof:superseded_by` فارغ للسجل المُهمَل. تحمل التزامات الإزالة العنوانين
"Remove superseded records" و"Remove deprecated records without a successor" على الفرع الافتراضي
لكل تفريعة.

## الترخيص

تأتي المعرّفات وعلاقات الخلف الخاصة بها من Who's On First، المنشور بموجب التراخيص المدرجة في
<https://whosonfirst.org/docs/licenses/>.

</div>
