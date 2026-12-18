<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-active.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
