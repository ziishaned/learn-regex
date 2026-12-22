<p align="center">
    <br/>
    <a href="https://github.com/ziishaned/learn-regex">	
        <img src="https://i.imgur.com/bYwl7Vf.png" alt="Learn Regex">
    </a>
</p>

<div dir="rtl">

## الترجمات:

* [English](../README.md)
* [German](../translations/README-de.md)
* [Español](../translations/README-es.md)
* [Français](../translations/README-fr.md)
* [Italiano](../translations/README-it.md)
* [Português do Brasil](../translations/README-pt_BR.md)
* [中文版](../translations/README-cn.md)
* [日本語](../translations/README-ja.md)
* [한국어](../translations/README-ko.md)
* [Turkish](../translations/README-tr.md)
* [Greek](../translations/README-gr.md)
* [Magyar](../translations/README-hu.md)
* [Polish](../translations/README-pl.md)
* [Русский](../translations/README-ru.md)
* [Tiếng Việt](../translations/README-vn.md)
* [Bahasa Indonesia](../translations/README-id.md)
* [فارسی](../translations/README-fa.md)
* [العربية](../translations/README-ar.md)
* [עברית](../translations/README-he.md)

## ما هو التعبير النمطي؟

<p>
    <a href="https://gum.co/learn-regex">
        <img src="https://img.shields.io/badge/-Download%20PDF%20-0a0a0a.svg?style=flat&colorA=0a0a0a" alt="تنزيل ملف PDF">
    </a>
</p>

> التعبير النمطي (regular expression) هو مجموعة من المحارف أو الرموز تُستخدم للعثور على نمط محدد داخل نص.

التعبير النمطي هو نمط تتم مطابقته مع سلسلة نصية مستهدفة من بداية النص إلى
نهايته (من اليسار إلى اليمين في النص الإنجليزي). تُستخدم التعابير النمطية
لاستبدال النصوص داخل السلاسل النصية، والتحقق من صحة النماذج، واستخراج جزء من
سلسلة نصية بناءً على مطابقة نمط، وغير ذلك الكثير. ومصطلح «regular expression»
طويل نسبيًا، لذا يُختصر عادةً إلى «regex» أو «regexp».

لنفترض أننا نكتب تطبيقًا ونريد وضع قواعد لاختيار اسم المستخدم. نريد السماح
بأن يحتوي اسم المستخدم على حروف وأرقام وشرطات سفلية وواصلات. ونريد أيضًا تحديد
عدد المحارف في اسم المستخدم حتى لا يبدو قبيحًا. يمكننا استخدام التعبير النمطي
التالي للتحقق من صحة اسم المستخدم:

<br/><br/>
<p align="center">
  <img src="../img/regexp-en.png" alt="تعبير نمطي">
</p>

يقبل التعبير النمطي السابق السلاسل النصية <span dir="ltr">`john_doe`</span> و <span dir="ltr">`jo-hn_doe`</span> و
<span dir="ltr">`john12_as`</span>. ولا يطابق السلسلة <span dir="ltr">`Jo`</span> لأنها تحتوي على حرف كبير ولأنها قصيرة جدًا
أيضًا.

> **ملاحظة:** تختلف صياغة التعابير النمطية قليلًا بين المحركات (engines)، وتسمى
> أيضًا «النكهات» (flavors)، مثل PCRE و JavaScript و Python و Java و <span dir="ltr">.NET</span>
> و POSIX. يلتزم هذا الدليل بالصياغة المتبعة في PCRE التي تشترك فيها معظم المحركات
> الحديثة، ويضم معظم الأمثلة رابطًا إلى [regex101](https://regex101.com) لتجربتها. بعض
> الميزات، مثل التحقق الخلفي (lookbehind)، غير متاحة في بعض المحركات، لذا يُنصح
> بمراجعة توثيق لغة البرمجة أو الأداة المستخدمة. وتتضمن ويكيبيديا
> [مقارنة بين محركات التعابير النمطية](https://en.wikipedia.org/wiki/Comparison_of_regular_expression_engines).

## جدول المحتويات

- [المطابقات الأساسية](#1-المطابقات-الأساسية)
- [المحارف الخاصة](#2-المحارف-الخاصة)
  - [النقطة](#21-النقطة)
  - [مجموعات المحارف](#22-مجموعات-المحارف)
    - [مجموعات المحارف المنفية](#221-مجموعات-المحارف-المنفية)
  - [التكرارات](#23-التكرارات)
    - [النجمة](#231-النجمة)
    - [علامة الجمع](#232-علامة-الجمع)
    - [علامة الاستفهام](#233-علامة-الاستفهام)
  - [الأقواس المعقوصة](#24-الأقواس-المعقوصة)
  - [مجموعات الالتقاط](#25-مجموعات-الالتقاط)
      - [مجموعات عدم الالتقاط](#251-مجموعات-عدم-الالتقاط)
      - [مجموعات الالتقاط المسماة](#252-مجموعات-الالتقاط-المسماة)
  - [التناوب](#26-التناوب)
  - [إفلات المحارف الخاصة](#27-إفلات-المحارف-الخاصة)
  - [المراسي](#28-المراسي)
    - [علامة الإقحام](#281-علامة-الإقحام)
    - [علامة الدولار](#282-علامة-الدولار)
    - [حدود الكلمات](#283-حدود-الكلمات)
- [مجموعات المحارف المختصرة](#3-مجموعات-المحارف-المختصرة)
  - [تصنيفات Unicode](#31-تصنيفات-unicode)
  - [فئات محارف POSIX](#32-فئات-محارف-posix)
- [التحققات المحيطة](#4-التحققات-المحيطة)
  - [التحقق الأمامي الإيجابي](#41-التحقق-الأمامي-الإيجابي)
  - [التحقق الأمامي السلبي](#42-التحقق-الأمامي-السلبي)
  - [التحقق الخلفي الإيجابي](#43-التحقق-الخلفي-الإيجابي)
  - [التحقق الخلفي السلبي](#44-التحقق-الخلفي-السلبي)
  - [الجمع بين التحققات المحيطة](#45-الجمع-بين-التحققات-المحيطة)
- [الرايات](#5-الرايات)
  - [تجاهل حالة الأحرف](#51-تجاهل-حالة-الأحرف)
  - [البحث العام](#52-البحث-العام)
  - [تعدد الأسطر](#53-تعدد-الأسطر)
  - [السطر الواحد](#54-السطر-الواحد)
  - [المعدّلات المضمنة](#55-المعدّلات-المضمنة)
- [المطابقة الجشعة مقابل المطابقة الكسولة](#6-المطابقة-الجشعة-مقابل-المطابقة-الكسولة)
- [المراجع الخلفية](#7-المراجع-الخلفية)
- [التراجع الكارثي](#8-التراجع-الكارثي)
- [التمارين](#9-التمارين)
- [قراءات إضافية](#قراءات-إضافية)

## 1. المطابقات الأساسية

التعبير النمطي ليس سوى نمط من المحارف نستخدمه لإجراء بحث داخل نص. فمثلًا،
يعني التعبير النمطي <span dir="ltr">`the`</span>: الحرف <span dir="ltr">`t`</span>، يليه الحرف <span dir="ltr">`h`</span>، يليه الحرف <span dir="ltr">`e`</span>.

<pre dir="ltr">
"the" => The fat cat sat on <a href="#learn-regex"><strong>the</strong></a> mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/dmRygT/1)

في الأمثلة الواردة في هذا الدليل، تُبرَز المطابقات في السلسلة النصية
التجريبية. وما لم يعرض المثال رايات (flags) صراحةً، كما في <span dir="ltr">`/the/g`</span>، فإن جميع
المطابقات تُبرَز كما لو كانت [الراية العامة](#52-البحث-العام) مفعّلة.

يطابق التعبير النمطي <span dir="ltr">`123`</span> السلسلة النصية <span dir="ltr">`123`</span>. وتتم مطابقة التعبير النمطي مع
السلسلة النصية المدخلة بمقارنة محارف التعبير النمطي بمحارف السلسلة المدخلة
واحدًا تلو الآخر بالترتيب. والتعابير النمطية حساسة عادةً لحالة الأحرف، لذا لن
يطابق التعبير النمطي <span dir="ltr">`The`</span> السلسلة النصية <span dir="ltr">`the`</span>.

<pre dir="ltr">
"The" => <a href="#learn-regex"><strong>The</strong></a> fat cat sat on the mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/1paXsy/1)

## 2. المحارف الخاصة

المحارف الخاصة (meta characters) هي اللبنات الأساسية للتعابير النمطية. فهي لا
تمثل نفسها، بل تُفسَّر بطريقة خاصة. ولبعض المحارف الخاصة معنى خاص، وتُكتب داخل
أقواس مربعة. المحارف الخاصة هي التالية:

|المحرف الخاص|الوصف|
|:----:|----|
|<span dir="ltr">.</span>|النقطة. مطابقة أي محرف واحد ما عدا فاصل السطر.|
|<span dir="ltr">[ ]</span>|فئة المحارف (character class). مطابقة أي محرف موجود بين القوسين المربعين.|
|<span dir="ltr">[^ ]</span>|فئة المحارف المنفية. مطابقة أي محرف غير موجود بين القوسين المربعين|
|<span dir="ltr">*</span>|مطابقة 0 أو أكثر من تكرارات الرمز السابق.|
|<span dir="ltr">+</span>|مطابقة 1 أو أكثر من تكرارات الرمز السابق.|
|<span dir="ltr">?</span>|جعل الرمز السابق اختياريًا.|
|<span dir="ltr">{n,m}</span>|الأقواس المعقوصة (braces). مطابقة ما لا يقل عن «n» ولا يزيد على «m» من تكرارات الرمز السابق.|
|<span dir="ltr">(xyz)</span>|مجموعة محارف متتابعة. مطابقة المحارف xyz بهذا الترتيب بالضبط.|
|<span dir="ltr">&#124;</span>|التناوب (alternation). مطابقة إما المحارف التي قبل الرمز أو المحارف التي بعده.|
|<span dir="ltr">&#92;</span>|إفلات (escape) المحرف التالي. يتيح ذلك مطابقة المحارف المحجوزة <span dir="ltr"><code>[ ] ( ) { } . * + ? ^ $ \ &#124;</code></span>|
|<span dir="ltr">^</span>|مطابقة بداية المدخل.|
|<span dir="ltr">$</span>|مطابقة نهاية المدخل.|

## 2.1 النقطة

النقطة <span dir="ltr">`.`</span> هي أبسط مثال على المحرف الخاص. فالمحرف الخاص <span dir="ltr">`.`</span> يطابق أي محرف
واحد، ولا يطابق محرفي الإرجاع (return) والسطر الجديد (newline). فمثلًا، يعني
التعبير النمطي <span dir="ltr">`.ar`</span>: أي محرف، يليه الحرف <span dir="ltr">`a`</span>، يليه الحرف <span dir="ltr">`r`</span>.

<pre dir="ltr">
".ar" => The <a href="#learn-regex"><strong>car</strong></a> <a href="#learn-regex"><strong>par</strong></a>ked in the <a href="#learn-regex"><strong>gar</strong></a>age.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/xc9GkU/1)

## 2.2 مجموعات المحارف

مجموعات المحارف (character sets) تسمى أيضًا فئات المحارف. وتُستخدم الأقواس
المربعة لتحديد مجموعات المحارف. وتُستخدم الواصلة داخل مجموعة المحارف لتحديد
نطاق المحارف. ولا يهم ترتيب نطاق المحارف داخل الأقواس المربعة. فمثلًا، يعني
التعبير النمطي <span dir="ltr">`[Tt]he`</span>: الحرف <span dir="ltr">`T`</span> الكبير أو الحرف <span dir="ltr">`t`</span> الصغير، يليه الحرف <span dir="ltr">`h`</span>،
يليه الحرف <span dir="ltr">`e`</span>.

<pre dir="ltr">
"[Tt]he" => <a href="#learn-regex"><strong>The</strong></a> car parked in <a href="#learn-regex"><strong>the</strong></a> garage.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/2ITLQ4/1)

أما النقطة داخل مجموعة المحارف فتعني نقطة حرفية. فالتعبير النمطي <span dir="ltr">`ar[.]`</span> يعني:
المحرف <span dir="ltr">`a`</span> الصغير، يليه الحرف <span dir="ltr">`r`</span>، يليه محرف النقطة <span dir="ltr">`.`</span>.

<pre dir="ltr">
"ar[.]" => A garage is a good place to park a c<a href="#learn-regex"><strong>ar.</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/wL3xtE/1)

### 2.2.1 مجموعات المحارف المنفية

بوجه عام، تمثل علامة الإقحام (caret) بداية السلسلة النصية، لكنها عندما تُكتب بعد القوس
المربع الافتتاحي تنفي مجموعة المحارف. فمثلًا، يعني التعبير النمطي <span dir="ltr">`[^c]ar`</span>: أي
محرف عدا <span dir="ltr">`c`</span>، يليه المحرف <span dir="ltr">`a`</span>، يليه الحرف <span dir="ltr">`r`</span>.

<pre dir="ltr">
"[^c]ar" => The car <a href="#learn-regex"><strong>par</strong></a>ked in the <a href="#learn-regex"><strong>gar</strong></a>age.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/nNNlq3/1)

## 2.3 التكرارات

تُستخدم المحارف الخاصة <span dir="ltr">`+`</span> و <span dir="ltr">`*`</span> و <span dir="ltr">`?`</span> لتحديد عدد المرات التي يمكن أن يتكرر
فيها نمط فرعي (subpattern). وتعمل هذه المحارف الخاصة بطرق مختلفة في مواقف
مختلفة.

### 2.3.1 النجمة

يطابق الرمز <span dir="ltr">`*`</span> صفرًا أو أكثر من تكرارات العنصر السابق. فالتعبير النمطي <span dir="ltr">`a*`</span>
يعني: صفر أو أكثر من تكرارات المحرف <span dir="ltr">`a`</span> الصغير السابق. لكن إذا ظهر الرمز بعد
مجموعة محارف أو فئة محارف فإنه يبحث عن تكرارات مجموعة المحارف كلها. فمثلًا،
يعني التعبير النمطي <span dir="ltr">`[a-z]*`</span>: أي عدد من الأحرف الصغيرة المتتالية.

<pre dir="ltr">
"[a-z]*" => T<a href="#learn-regex"><strong>he</strong></a> <a href="#learn-regex"><strong>car</strong></a> <a href="#learn-regex"><strong>parked</strong></a> <a href="#learn-regex"><strong>in</strong></a> <a href="#learn-regex"><strong>the</strong></a> <a href="#learn-regex"><strong>garage</strong></a> #21.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/7m8me5/1)

يمكن استخدام الرمز <span dir="ltr">`*`</span> مع المحرف الخاص <span dir="ltr">`.`</span> لمطابقة أي سلسلة من المحارف <span dir="ltr">`.*`</span>.
ويمكن استخدام الرمز <span dir="ltr">`*`</span> مع محرف المسافة البيضاء (whitespace) <span dir="ltr">`\s`</span> لمطابقة سلسلة من محارف
المسافات البيضاء. فمثلًا، يعني التعبير <span dir="ltr">`\s*cat\s*`</span>: صفر أو أكثر من المسافات، يليها
الحرف <span dir="ltr">`c`</span> الصغير، يليه الحرف <span dir="ltr">`a`</span> الصغير، يليه الحرف <span dir="ltr">`t`</span> الصغير، يليه صفر أو
أكثر من المسافات.

<pre dir="ltr">
"\s*cat\s*" => The fat<a href="#learn-regex"><strong> cat </strong></a>sat on the con<a href="#learn-regex"><strong>cat</strong></a>enation.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/gGrwuz/1)

### 2.3.2 علامة الجمع

يطابق الرمز <span dir="ltr">`+`</span> تكرارًا واحدًا أو أكثر للمحرف السابق. فمثلًا، يعني التعبير
النمطي <span dir="ltr">`c.+t`</span>: الحرف <span dir="ltr">`c`</span> الصغير، يليه محرف واحد على الأقل، يليه الحرف <span dir="ltr">`t`</span>
الصغير. ويجب التوضيح أن الحرف <span dir="ltr">`t`</span> المقصود هو آخر حرف <span dir="ltr">`t`</span> في الجملة.

<pre dir="ltr">
"c.+t" => The fat <a href="#learn-regex"><strong>cat sat on the mat</strong></a>.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/Dzf9Aa/1)

يظهر الفرق بين <span dir="ltr">`+`</span> و <span dir="ltr">`*`</span> حين يُحتمل ألا يوجد ما يتكرر: فالتعبير <span dir="ltr">`ca*t`</span> يطابق
<span dir="ltr">`ct`</span> و <span dir="ltr">`cat`</span> و <span dir="ltr">`caat`</span>، بينما يطابق <span dir="ltr">`ca+t`</span> السلسلتين <span dir="ltr">`cat`</span> و <span dir="ltr">`caat`</span> فقط.

### 2.3.3 علامة الاستفهام

في التعابير النمطية، يجعل المحرف الخاص <span dir="ltr">`?`</span> المحرف السابق اختياريًا. ويطابق هذا
الرمز ظهور المحرف السابق مرة واحدة أو عدم ظهوره. فمثلًا، يعني التعبير النمطي
<span dir="ltr">`[T]?he`</span>: الحرف <span dir="ltr">`T`</span> الكبير اختياريًا، يليه الحرف <span dir="ltr">`h`</span> الصغير، يليه الحرف <span dir="ltr">`e`</span>
الصغير.

<pre dir="ltr">
"[T]he" => <a href="#learn-regex"><strong>The</strong></a> car is parked in the garage.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/cIg9zm/1)

<pre dir="ltr">
"[T]?he" => <a href="#learn-regex"><strong>The</strong></a> car is parked in t<a href="#learn-regex"><strong>he</strong></a> garage.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/kPpO2x/1)

## 2.4 الأقواس المعقوصة

في التعابير النمطية، تُستخدم الأقواس المعقوصة، وتسمى أيضًا
محددات الكمية (quantifiers)، لتحديد عدد المرات التي يمكن أن يتكرر فيها محرف أو مجموعة من
المحارف. فمثلًا، يعني التعبير النمطي <span dir="ltr">`[0-9]{2,3}`</span>: مطابقة رقمين على الأقل
و 3 أرقام على الأكثر، من 0 إلى 9.

<pre dir="ltr">
"[0-9]{2,3}" => The number was 9.<a href="#learn-regex"><strong>999</strong></a>7 but we rounded it off to <a href="#learn-regex"><strong>10</strong></a>.0.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/juM86s/1)

يمكننا حذف العدد الثاني. فمثلًا، يعني التعبير النمطي <span dir="ltr">`[0-9]{2,}`</span>: مطابقة رقمين
أو أكثر. وإذا حذفنا الفاصلة أيضًا، فإن التعبير النمطي <span dir="ltr">`[0-9]{3}`</span> يعني: مطابقة
3 أرقام بالضبط.

<pre dir="ltr">
"[0-9]{2,}" => The number was 9.<a href="#learn-regex"><strong>9997</strong></a> but we rounded it off to <a href="#learn-regex"><strong>10</strong></a>.0.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/Gdy4w5/1)

<pre dir="ltr">
"[0-9]{3}" => The number was 9.<a href="#learn-regex"><strong>999</strong></a>7 but we rounded it off to 10.0.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/Sivu30/1)

## 2.5 مجموعات الالتقاط

مجموعة الالتقاط (capturing group) هي مجموعة من الأنماط الفرعية تُكتب داخل
أقواس <span dir="ltr">`(...)`</span>. وكما ذُكر سابقًا، إذا وضعنا في التعابير النمطية محدد كمية بعد
محرف فإنه يكرر المحرف السابق. أما إذا وضعناه بعد مجموعة التقاط فإنه يكرر
مجموعة الالتقاط كلها. فمثلًا، يطابق التعبير النمطي <span dir="ltr">`(ab)*`</span> صفرًا أو أكثر من
تكرارات «ab». ويمكننا أيضًا استخدام المحرف الخاص <span dir="ltr">`|`</span> للتناوب داخل مجموعة
الالتقاط. فمثلًا، يعني التعبير النمطي <span dir="ltr">`(c|g|p)ar`</span>: الحرف <span dir="ltr">`c`</span> أو <span dir="ltr">`g`</span> أو <span dir="ltr">`p`</span>
الصغير، يليه <span dir="ltr">`a`</span>، يليه <span dir="ltr">`r`</span>.

<pre dir="ltr">
"(c|g|p)ar" => The <a href="#learn-regex"><strong>car</strong></a> is <a href="#learn-regex"><strong>par</strong></a>ked in the <a href="#learn-regex"><strong>gar</strong></a>age.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/tUxrBG/1)

يُلاحظ أن مجموعات الالتقاط لا تطابق المحارف فحسب، بل تلتقطها أيضًا لاستخدامها
في لغة البرمجة المضيفة (parent language). وقد تكون اللغة المضيفة
هي Python أو JavaScript أو أي لغة تقريبًا تنفذ التعابير النمطية في تعريف دالة.

### 2.5.1 مجموعات عدم الالتقاط

مجموعة عدم الالتقاط (non-capturing group) هي مجموعة التقاط تطابق المحارف لكنها لا تلتقط المجموعة.
وتُكتب بوضع علامة الاستفهام <span dir="ltr">`?`</span> تليها النقطتان <span dir="ltr">`:`</span> داخل الأقواس <span dir="ltr">`(...)`</span>. فمثلًا،
يشبه التعبير النمطي <span dir="ltr">`(?:c|g|p)ar`</span> التعبير <span dir="ltr">`(c|g|p)ar`</span> في أنه يطابق المحارف
نفسها لكنه لا ينشئ مجموعة التقاط.

<pre dir="ltr">
"(?:c|g|p)ar" => The <a href="#learn-regex"><strong>car</strong></a> is <a href="#learn-regex"><strong>par</strong></a>ked in the <a href="#learn-regex"><strong>gar</strong></a>age.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/Rm7Me8/1)

قد تكون مجموعات عدم الالتقاط مفيدة عند استخدامها في ميزة البحث والاستبدال، أو
عند خلطها مع مجموعات الالتقاط للحفاظ على وضوح الصورة العامة عند إنتاج أي نوع آخر
من المخرجات. انظر أيضًا [4. التحققات المحيطة](#4-التحققات-المحيطة).

### 2.5.2 مجموعات الالتقاط المسماة

تُرقَّم مجموعات الالتقاط من بداية التعبير النمطي إلى نهايته، مما يصعّب تتبعها
عندما يحتوي التعبير النمطي على عدة مجموعات. ويمكن بدلًا من ذلك إعطاء مجموعة
الالتقاط اسمًا بكتابة <span dir="ltr">`?<name>`</span> مباشرة بعد القوس الافتتاحي. فمثلًا، يعني
التعبير النمطي <span dir="ltr">`(?<year>[0-9]{4})-(?<month>[0-9]{2})`</span>: أربعة أرقام تُلتقط في
مجموعة اسمها <span dir="ltr">`year`</span>، تليها واصلة، يليها رقمان يُلتقطان في مجموعة اسمها <span dir="ltr">`month`</span>.

<pre dir="ltr">
"(?&lt;year>[0-9]{4})-(?&lt;month>[0-9]{2})" => The report is due on <a href="#learn-regex"><strong>2024-06</strong></a>.
</pre>

تتيح لغة البرمجة المضيفة بعد ذلك الوصول إلى النص الملتقط بالاسم. ففي JavaScript
مثلًا، تكون قيمة <span dir="ltr">`match.groups.year`</span> هي <span dir="ltr">`2024`</span> وقيمة <span dir="ltr">`match.groups.month`</span> هي
<span dir="ltr">`06`</span>. وتستخدم بعض اللغات صياغة مختلفة قليلًا: فمثلًا تكتب Python المجموعات
المسماة على الشكل <span dir="ltr">`(?P<name>...)`</span>.

## 2.6 التناوب

يُستخدم الشريط العمودي <span dir="ltr">`|`</span> في التعابير النمطية لتعريف التناوب. والتناوب يشبه
عبارة «أو» (OR) بين عدة تعابير. وقد يخطر في البال الآن أن مجموعات المحارف
والتناوب يعملان بالطريقة نفسها، لكن الفرق الكبير بينهما أن مجموعات المحارف تعمل
على مستوى المحرف بينما يعمل التناوب على مستوى التعبير. فمثلًا، يعني التعبير
النمطي <span dir="ltr">`(T|t)he|car`</span>: إما (الحرف <span dir="ltr">`T`</span> الكبير أو الحرف <span dir="ltr">`t`</span> الصغير، يليه الحرف <span dir="ltr">`h`</span>
الصغير، يليه الحرف <span dir="ltr">`e`</span> الصغير) أو (الحرف <span dir="ltr">`c`</span> الصغير، يليه الحرف <span dir="ltr">`a`</span> الصغير،
يليه الحرف <span dir="ltr">`r`</span> الصغير). ويُلاحظ أن الأقواس أُضيفت للتوضيح، لبيان أن تحقق أي من
التعبيرين اللذين بين الأقواس يؤدي إلى حدوث المطابقة.

<pre dir="ltr">
"(T|t)he|car" => <a href="#learn-regex"><strong>The</strong></a> <a href="#learn-regex"><strong>car</strong></a> is parked in <a href="#learn-regex"><strong>the</strong></a> garage.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/fBXyX0/1)

## 2.7 إفلات المحارف الخاصة

تُستخدم الشرطة المائلة العكسية <span dir="ltr">`\`</span> في التعابير النمطية لإفلات المحرف
التالي. ويتيح ذلك تضمين المحارف المحجوزة مثل <span dir="ltr">`{ } [ ] / \ + * . $ ^ | ?`</span>
كمحارف مطابقة. ولاستخدام أحد هذه المحارف الخاصة كمحرف مطابقة، يُسبق بالمحرف <span dir="ltr">`\`</span>.

فمثلًا، يُستخدم التعبير النمطي <span dir="ltr">`.`</span> لمطابقة أي محرف عدا السطر الجديد. أما مطابقة
<span dir="ltr">`.`</span> نفسها في السلسلة النصية المدخلة فتتطلب إفلاتها. فمثلًا، يعني التعبير النمطي <span dir="ltr">`(f|c|m)at\.?`</span>: الحرف <span dir="ltr">`f`</span> أو <span dir="ltr">`c`</span>
أو <span dir="ltr">`m`</span> الصغير، يليه الحرف <span dir="ltr">`a`</span> الصغير، يليه الحرف <span dir="ltr">`t`</span> الصغير، يليه المحرف <span dir="ltr">`.`</span>
اختياريًا.

<pre dir="ltr">
"(f|c|m)at\.?" => The <a href="#learn-regex"><strong>fat</strong></a> <a href="#learn-regex"><strong>cat</strong></a> sat on the <a href="#learn-regex"><strong>mat.</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/DOc5Nu/1)

## 2.8 المراسي

تُستخدم المراسي (anchors) في التعابير النمطية للتحقق مما إذا كان الرمز المطابق
هو الرمز الأول أو الرمز الأخير في السلسلة النصية المدخلة. والمراسي نوعان:
النوع الأول هو علامة الإقحام <span dir="ltr">`^`</span> التي تتحقق مما إذا كان المحرف المطابق هو أول
محرف في المدخل، والنوع الثاني هو علامة الدولار <span dir="ltr">`$`</span> التي تتحقق مما إذا كان
المحرف المطابق هو آخر محرف في السلسلة النصية المدخلة. وبالإضافة إلى ذلك،
تتحقق حدود الكلمة (word boundary) <span dir="ltr">`\b`</span> مما إذا كانت المطابقة عند بداية الكلمة أو نهايتها.

### 2.8.1 علامة الإقحام

تُستخدم علامة الإقحام <span dir="ltr">`^`</span> للتحقق مما إذا كان المحرف المطابق هو أول محرف في
السلسلة النصية المدخلة. فإذا طبقنا التعبير النمطي <span dir="ltr">`^a`</span> (أي أن «a» يجب أن يكون
المحرف الأول) على السلسلة <span dir="ltr">`abc`</span>، فإنه سيطابق <span dir="ltr">`a`</span>. أما إذا طبقنا التعبير
النمطي <span dir="ltr">`^b`</span> على السلسلة نفسها، فلن يطابق شيئًا، لأن «b» في السلسلة <span dir="ltr">`abc`</span> ليس
المحرف الأول. لننظر إلى تعبير نمطي آخر هو <span dir="ltr">`^(T|t)he`</span> ويعني: الحرف <span dir="ltr">`T`</span> الكبير
أو الحرف <span dir="ltr">`t`</span> الصغير يجب أن يكون أول محرف في السلسلة، يليه الحرف <span dir="ltr">`h`</span> الصغير،
يليه الحرف <span dir="ltr">`e`</span> الصغير.

<pre dir="ltr">
"(T|t)he" => <a href="#learn-regex"><strong>The</strong></a> car is parked in <a href="#learn-regex"><strong>the</strong></a> garage.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/5ljjgB/1)

<pre dir="ltr">
"^(T|t)he" => <a href="#learn-regex"><strong>The</strong></a> car is parked in the garage.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/jXrKne/1)

### 2.8.2 علامة الدولار

تُستخدم علامة الدولار <span dir="ltr">`$`</span> للتحقق مما إذا كان المحرف المطابق هو آخر محرف في
السلسلة النصية. فمثلًا، يعني التعبير النمطي <span dir="ltr">`(at\.)$`</span>: الحرف <span dir="ltr">`a`</span> الصغير، يليه
الحرف <span dir="ltr">`t`</span> الصغير، يليه المحرف <span dir="ltr">`.`</span>، على أن تكون المطابقة عند نهاية السلسلة
النصية.

<pre dir="ltr">
"(at\.)" => The fat c<a href="#learn-regex"><strong>at.</strong></a> s<a href="#learn-regex"><strong>at.</strong></a> on the m<a href="#learn-regex"><strong>at.</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/y4Au4D/1)

<pre dir="ltr">
"(at\.)$" => The fat cat. sat. on the m<a href="#learn-regex"><strong>at.</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/t0AkOd/1)

يجب الحذر عند استخدام <span dir="ltr">`$`</span> للتحقق من صحة المدخلات. ففي كثير من المحركات
(ومنها PCRE و Python و Java و <span dir="ltr">.NET</span>، ولكن ليس JavaScript) يطابق <span dir="ltr">`$`</span> أيضًا
الموضع الذي يسبق فاصل السطر الواقع في نهاية السلسلة النصية تمامًا، ولذلك يقبل التعبير
<span dir="ltr">`^[a-z]+$`</span> السلسلة <span dir="ltr">`abc`</span> متبوعة بفاصل سطر أيضًا. وإذا كان ذلك مهمًا، فيمكن
استخدام المرساة التي لا تطابق إلا عند نهاية السلسلة النصية تمامًا: تُستخدم <span dir="ltr">`\Z`</span>
في Python، و <span dir="ltr">`\z`</span> في معظم المحركات الأخرى.

### 2.8.3 حدود الكلمات

تطابق حدود الكلمة <span dir="ltr">`\b`</span> موضعًا وليس محرفًا: الموضع بين محرف كلمة (<span dir="ltr">`\w`</span>) ومحرف
ليس من محارف الكلمات (<span dir="ltr">`\W`</span>)، أو بين محرف كلمة وبداية السلسلة النصية أو نهايتها. وتُستخدم
غالبًا للبحث عن كلمات كاملة. فمثلًا، يعني التعبير النمطي <span dir="ltr">`\bfat\b`</span>: الحرف <span dir="ltr">`f`</span>
الصغير، يليه الحرف <span dir="ltr">`a`</span> الصغير، يليه الحرف <span dir="ltr">`t`</span> الصغير، على أن تكون المطابقة
كلمة قائمة بذاتها وليست جزءًا من كلمة أطول.

<pre dir="ltr">
"\bfat\b" => The <a href="#learn-regex"><strong>fat</strong></a> cat. sat. on the mat with the fatty rat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/y4Au4D/8)

إذا وضعنا حدود الكلمة في البداية فقط، فإن التعبير النمطي <span dir="ltr">`\bfat`</span> يطابق كل <span dir="ltr">`fat`</span>
يقع في بداية كلمة.

<pre dir="ltr">
"\bfat" => The <a href="#learn-regex"><strong>fat</strong></a> cat. sat. on the mat with the <a href="#learn-regex"><strong>fat</strong></a>ty cat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/nAOq0x/1)

والعكس هو <span dir="ltr">`\B`</span> الذي يطابق كل موضع ليس حدًّا للكلمة.

## 3. مجموعات المحارف المختصرة

هناك عدد من الاختصارات المريحة لمجموعات المحارف والتعابير النمطية الشائعة
الاستخدام:

|الاختصار|الوصف|
|:----:|----|
|<span dir="ltr">.</span>|أي محرف عدا السطر الجديد|
|<span dir="ltr">\w</span>|مطابقة المحارف الأبجدية الرقمية والشرطة السفلية: <span dir="ltr">`[a-zA-Z0-9_]`</span>|
|<span dir="ltr">\W</span>|مطابقة كل شيء عدا المحارف الأبجدية الرقمية والشرطة السفلية: <span dir="ltr">`[^\w]`</span>|
|<span dir="ltr">\d</span>|مطابقة الأرقام: <span dir="ltr">`[0-9]`</span>|
|<span dir="ltr">\D</span>|مطابقة غير الأرقام: <span dir="ltr">`[^\d]`</span>|
|<span dir="ltr">\s</span>|مطابقة محارف المسافات البيضاء: <span dir="ltr">`[\t\n\f\r\p{Z}]`</span>|
|<span dir="ltr">\S</span>|مطابقة المحارف التي ليست مسافات بيضاء: <span dir="ltr">`[^\s]`</span>|

### 3.1 تصنيفات Unicode

لا تغطي مجموعة المحارف مثل <span dir="ltr">`[a-zA-Z]`</span> سوى حروف الأبجدية الإنجليزية. ولمطابقة
الحروف في أي لغة يمكن استخدام تصنيفات Unicode التي تُكتب <span dir="ltr">`\p{...}`</span>. فمثلًا،
يطابق <span dir="ltr">`\p{L}`</span> أي نوع من الحروف في أي لغة.

|الاختصار|الوصف|
|:----:|----|
|<span dir="ltr">\p{L}</span>|مطابقة أي حرف|
|<span dir="ltr">\p{Lu}</span>|مطابقة أي حرف كبير|
|<span dir="ltr">\p{Ll}</span>|مطابقة أي حرف صغير|
|<span dir="ltr">\p{N}</span>|مطابقة أي نوع من الأرقام|
|<span dir="ltr">\p{P}</span>|مطابقة أي محرف ترقيم|
|<span dir="ltr">\p{Z}</span>|مطابقة أي فاصل، مثل المسافة أو المسافة غير القابلة للقطع، ولكن ليس محرف التبويب (tab) ولا محرفي فاصل السطر <span dir="ltr">`\n`</span> و <span dir="ltr">`\r`</span>|
|<span dir="ltr">\P{L}</span>|مطابقة أي شيء ليس حرفًا (الحرف <span dir="ltr">`P`</span> الكبير ينفي التصنيف)|

فمثلًا، يعني التعبير النمطي <span dir="ltr">`\p{L}+`</span>: حرف واحد أو أكثر على التوالي.

<pre dir="ltr">
"\p{L}+" => <a href="#learn-regex"><strong>naïve</strong></a> <a href="#learn-regex"><strong>café</strong></a> <a href="#learn-regex"><strong>東京</strong></a> 42
</pre>

تدعم كل من PCRE و Java و <span dir="ltr">.NET</span> و Ruby و Go هذه التصنيفات. وتدعمها JavaScript
عند تفعيل الراية <span dir="ltr">`u`</span>، كما في <span dir="ltr">`/\p{L}+/gu`</span>. أما وحدة <span dir="ltr">`re`</span> المدمجة في Python
فلا تدعمها.

### 3.2 فئات محارف POSIX

فئات محارف POSIX طريقة أخرى لكتابة مجموعات المحارف الشائعة الاستخدام. وتُكتب
<span dir="ltr">`[:name:]`</span> ولا تصح إلا داخل الأقواس المربعة لمجموعة المحارف، ولذلك فإن التعبير
النمطي الذي يطابق رقمًا هو <span dir="ltr">`[[:digit:]]`</span>. ويمكن دمجها مع محارف أخرى في
المجموعة نفسها: فالتعبير <span dir="ltr">`[[:alpha:]_]`</span> يطابق حرفًا أو شرطة سفلية.

|الفئة|الوصف|
|:----:|----|
|<span dir="ltr">[:alpha:]</span>|الحروف|
|<span dir="ltr">[:digit:]</span>|الأرقام|
|<span dir="ltr">[:alnum:]</span>|الحروف والأرقام|
|<span dir="ltr">[:upper:]</span>|الحروف الكبيرة|
|<span dir="ltr">[:lower:]</span>|الحروف الصغيرة|
|<span dir="ltr">[:space:]</span>|محارف المسافات البيضاء|
|<span dir="ltr">[:punct:]</span>|محارف الترقيم|
|<span dir="ltr">[:xdigit:]</span>|الأرقام السداسية العشرية: <span dir="ltr">`[0-9a-fA-F]`</span>|

<pre dir="ltr">
"[[:digit:]]+" => The number was <a href="#learn-regex"><strong>9</strong></a>.<a href="#learn-regex"><strong>9997</strong></a> but we rounded it off to <a href="#learn-regex"><strong>10</strong></a>.<a href="#learn-regex"><strong>0</strong></a>.
</pre>

تدعم PCRE و Ruby وأدوات POSIX مثل <span dir="ltr">`grep`</span> و <span dir="ltr">`sed`</span> و <span dir="ltr">`awk`</span> هذه الفئات.
أما في JavaScript و Python و Java و <span dir="ltr">.NET</span> فهي غير متاحة.

## 4. التحققات المحيطة

التحققات الخلفية والتحققات الأمامية (lookaheads)، وتسمى أيضًا التحققات
المحيطة (lookarounds)، هي أنواع خاصة من ***مجموعات عدم الالتقاط*** (تُستخدم
لمطابقة نمط دون تضمينه في قائمة المطابقات). وتُستخدم التحققات المحيطة عندما
يُشترط أن يأتي قبل النمط أو بعده نمط آخر. فمثلًا، لنفترض أننا نريد الحصول على جميع
الأرقام التي يسبقها المحرف <span dir="ltr">`$`</span> من السلسلة <span dir="ltr">`$4.44 and $10.88`</span>. سنستخدم
التعبير النمطي <span dir="ltr">`(?<=\$)[0-9\.]*`</span> الذي يعني: الحصول على جميع الأرقام التي تحتوي
على المحرف <span dir="ltr">`.`</span> ويسبقها المحرف <span dir="ltr">`$`</span>. وفيما يلي التحققات المحيطة المستخدمة في
التعابير النمطية:

|الرمز|الوصف|
|:----:|----|
|<span dir="ltr">?=</span>|تحقق أمامي إيجابي|
|<span dir="ltr">?!</span>|تحقق أمامي سلبي|
|<span dir="ltr">?<=</span>|تحقق خلفي إيجابي|
|<span dir="ltr">?<!</span>|تحقق خلفي سلبي|

يُلاحظ أن بعض محركات التعابير النمطية لا تدعم التحقق الخلفي. فمثلًا، لا
تدعمه JavaScript إلا منذ ES2018، وتفشل المتصفحات الأقدم (مثل Safari قبل
الإصدار 16.4، ويشمل ذلك كل متصفح على iOS قبل الإصدار 16.4) في تحليل تعبير
نمطي يحتوي على تحقق خلفي.

### 4.1 التحقق الأمامي الإيجابي

يشترط التحقق الأمامي الإيجابي أن يأتي تعبير التحقق الأمامي بعد الجزء الأول
من التعبير. وتحتوي المطابقة الناتجة على النص الذي طابقه الجزء الأول من
التعبير فقط. ولتعريف تحقق أمامي إيجابي تُستخدم الأقواس، وداخلها تُستخدم علامة
استفهام مع علامة مساواة هكذا: <span dir="ltr">`(?=...)`</span>. ويُكتب تعبير التحقق الأمامي بعد
علامة المساواة داخل الأقواس. فمثلًا، يعني التعبير النمطي <span dir="ltr">`(T|t)he(?=\sfat)`</span>:
مطابقة الحرف <span dir="ltr">`t`</span> الصغير أو <span dir="ltr">`T`</span> الكبير، يليه الحرف <span dir="ltr">`h`</span>، يليه الحرف <span dir="ltr">`e`</span>. وفي
الأقواس عرّفنا تحققًا أماميًا إيجابيًا يطلب من محرك التعابير النمطية مطابقة
<span dir="ltr">`The`</span> أو <span dir="ltr">`the`</span> فقط إذا تبعهما محرف مسافة بيضاء ثم الكلمة <span dir="ltr">`fat`</span>.

<pre dir="ltr">
"(T|t)he(?=\sfat)" => <a href="#learn-regex"><strong>The</strong></a> fat cat sat on the mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/IDDARt/1)

### 4.2 التحقق الأمامي السلبي

تُستخدم التحققات الأمامية السلبية عندما نحتاج إلى الحصول من السلسلة
النصية المدخلة على كل المطابقات التي لا يتبعها نمط معين. ويُكتب التحقق الأمامي السلبي بالطريقة
نفسها التي يُكتب بها التحقق الأمامي الإيجابي. والفرق الوحيد أننا نستخدم علامة
التعجب <span dir="ltr">`!`</span> بدلًا من علامة المساواة <span dir="ltr">`=`</span> للدلالة على النفي، أي <span dir="ltr">`(?!...)`</span>. لننظر
إلى التعبير النمطي <span dir="ltr">`(T|t)he(?!\sfat)`</span> الذي يعني: الحصول من السلسلة المدخلة على كل كلمة <span dir="ltr">`The`</span>
أو <span dir="ltr">`the`</span> لا يتبعها محرف مسافة ثم الكلمة <span dir="ltr">`fat`</span>.

<pre dir="ltr">
"(T|t)he(?!\sfat)" => The fat cat sat on <a href="#learn-regex"><strong>the</strong></a> mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/V32Npg/1)

### 4.3 التحقق الخلفي الإيجابي

تُستخدم التحققات الخلفية الإيجابية للحصول على كل المطابقات التي يسبقها نمط
محدد. وتُكتب التحققات الخلفية الإيجابية هكذا <span dir="ltr">`(?<=...)`</span>. فمثلًا، يعني التعبير
النمطي <span dir="ltr">`(?<=(T|t)he\s)(fat|mat)`</span>: الحصول من السلسلة المدخلة على كل كلمة <span dir="ltr">`fat`</span> أو <span dir="ltr">`mat`</span>
تأتي بعد الكلمة <span dir="ltr">`The`</span> أو <span dir="ltr">`the`</span>.

<pre dir="ltr">
"(?&lt;=(T|t)he\s)(fat|mat)" => The <a href="#learn-regex"><strong>fat</strong></a> cat sat on the <a href="#learn-regex"><strong>mat</strong></a>.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/avH165/1)

### 4.4 التحقق الخلفي السلبي

تُستخدم التحققات الخلفية السلبية للحصول على كل المطابقات التي لا يسبقها نمط
محدد. وتُكتب التحققات الخلفية السلبية هكذا <span dir="ltr">`(?<!...)`</span>. فمثلًا، يعني التعبير
النمطي <span dir="ltr">`(?<!(T|t)he\s)(cat)`</span>: الحصول من السلسلة المدخلة على كل كلمة <span dir="ltr">`cat`</span>
لا تأتي بعد الكلمة <span dir="ltr">`The`</span> أو <span dir="ltr">`the`</span>.

<pre dir="ltr">
"(?&lt;!(T|t)he\s)(cat)" => The cat sat on <a href="#learn-regex"><strong>cat</strong></a>.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/8Efx5G/1)

### 4.5 الجمع بين التحققات المحيطة

لا يفحص التحقق المحيط إلا نمطه ولا يتقدم في السلسلة النصية المدخلة. ويعني هذا
أنه يمكن وضع عدة تحققات محيطة في الموضع نفسه، ويجب أن تنجح جميعها، وهو ما
يشبه عمل «و» (AND) المنطقية بين الشروط. فمثلًا، يعني التعبير النمطي
<span dir="ltr">`^(?=.*[0-9])(?=.*[a-z]).{8,}$`</span>: من بداية السطر، يجب أن يوجد رقم في موضع
لاحق، و (AND) يجب أن يوجد حرف صغير في موضع لاحق، ويجب أن يكون السطر مؤلفًا
من 8 محارف على الأقل.

<pre dir="ltr">
"/^(?=.*[0-9])(?=.*[a-z]).{8,}$/gm" => password
                                       <a href="#learn-regex"><strong>passw0rd</strong></a>
                                       12345678
</pre>

## 5. الرايات

الرايات تسمى أيضًا معدّلات (modifiers) لأنها تعدّل ناتج التعبير النمطي. ويمكن
استخدام هذه الرايات بأي ترتيب أو تركيبة، وهي جزء لا يتجزأ من RegExp نفسه.

|الراية|الوصف|
|:----:|----|
|<span dir="ltr">i</span>|تجاهل حالة الأحرف: تكون المطابقة غير حساسة لحالة الأحرف.|
|<span dir="ltr">g</span>|البحث العام: العثور على جميع المطابقات وليس الأولى فقط.|
|<span dir="ltr">m</span>|تعدد الأسطر: تعمل المحارف الخاصة للمراسي على كل سطر.|
|<span dir="ltr">s</span>|السطر الواحد: تطابق النقطة فواصل الأسطر أيضًا.|

### 5.1 تجاهل حالة الأحرف

يُستخدم المعدّل <span dir="ltr">`i`</span> لإجراء مطابقة تتجاهل حالة الأحرف. فمثلًا، يعني التعبير
النمطي <span dir="ltr">`/The/gi`</span>: الحرف <span dir="ltr">`T`</span> الكبير، يليه الحرف <span dir="ltr">`h`</span> الصغير، يليه الحرف <span dir="ltr">`e`</span>.
وفي نهاية التعبير النمطي تطلب الراية <span dir="ltr">`i`</span> من محرك التعابير النمطية تجاهل حالة
الأحرف. وكما يظهر في المثال، أضفنا أيضًا الراية <span dir="ltr">`g`</span> لأننا نريد البحث عن النمط
في كامل السلسلة النصية المدخلة.

<pre dir="ltr">
"The" => <a href="#learn-regex"><strong>The</strong></a> fat cat sat on the mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/dpQyf9/1)

<pre dir="ltr">
"/The/gi" => <a href="#learn-regex"><strong>The</strong></a> fat cat sat on <a href="#learn-regex"><strong>the</strong></a> mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/ahfiuh/1)

### 5.2 البحث العام

يُستخدم المعدّل <span dir="ltr">`g`</span> لإجراء مطابقة عامة (يعثر على كل المطابقات بدلًا من التوقف
بعد المطابقة الأولى). فمثلًا، يعني التعبير النمطي <span dir="ltr">`/.(at)/g`</span>: أي محرف عدا
السطر الجديد، يليه الحرف <span dir="ltr">`a`</span> الصغير، يليه الحرف <span dir="ltr">`t`</span> الصغير. ولأننا وضعنا
الراية <span dir="ltr">`g`</span> في نهاية التعبير النمطي، فإنه سيعثر الآن على كل المطابقات في
السلسلة النصية المدخلة، وليس الأولى فقط (وهو السلوك الافتراضي).

<pre dir="ltr">
"/.(at)/" => The <a href="#learn-regex"><strong>fat</strong></a> cat sat on the mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/jnk6gM/1)

<pre dir="ltr">
"/.(at)/g" => The <a href="#learn-regex"><strong>fat</strong></a> <a href="#learn-regex"><strong>cat</strong></a> <a href="#learn-regex"><strong>sat</strong></a> on the <a href="#learn-regex"><strong>mat</strong></a>.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/dO1nef/1)

### 5.3 تعدد الأسطر

يُستخدم المعدّل <span dir="ltr">`m`</span> لإجراء مطابقة متعددة الأسطر. وكما ناقشنا سابقًا، تُستخدم
المراسي <span dir="ltr">`(^, $)`</span> للتحقق مما إذا كان النمط في بداية المدخل أو نهايته. لكن إذا
أردنا أن تعمل المراسي على كل سطر، فإننا نستخدم الراية <span dir="ltr">`m`</span>. فمثلًا، يعني
التعبير النمطي <span dir="ltr">`/.at(.)?$/gm`</span>: أي محرف عدا السطر الجديد، يليه الحرف <span dir="ltr">`a`</span>
الصغير، يليه الحرف <span dir="ltr">`t`</span> الصغير، ثم، اختياريًا، أي شيء عدا السطر الجديد. وبسبب
الراية <span dir="ltr">`m`</span>، يطابق محرك التعابير النمطية الأنماط الآن عند نهاية كل سطر في
السلسلة النصية.

<pre dir="ltr">
"/.at(.)?$/" => The fat
                cat sat
                on the <a href="#learn-regex"><strong>mat.</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/hoGMkP/1)

<pre dir="ltr">
"/.at(.)?$/gm" => The <a href="#learn-regex"><strong>fat</strong></a>
                  cat <a href="#learn-regex"><strong>sat</strong></a>
                  on the <a href="#learn-regex"><strong>mat.</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/E88WE2/1)

### 5.4 السطر الواحد

كما ناقشنا سابقًا، تطابق النقطة <span dir="ltr">`.`</span> أي محرف عدا فاصل السطر. ويجعل المعدّل <span dir="ltr">`s`</span>،
ويسمى أيضًا «dot all»، النقطة تطابق فواصل الأسطر أيضًا، بحيث يمكن لنمط مثل
<span dir="ltr">`.*`</span> أن يستمر عبر عدة أسطر. فمثلًا، يعني التعبير النمطي <span dir="ltr">`/The.*mat/s`</span>: الكلمة
<span dir="ltr">`The`</span>، يليها أي عدد من المحارف أيًّا كانت، بما فيها فواصل الأسطر، تليها الكلمة <span dir="ltr">`mat`</span>.

<pre dir="ltr">
"/The.*mat/" => The fat
                cat sat on the mat.
</pre>

<pre dir="ltr">
"/The.*mat/s" => <a href="#learn-regex"><strong>The fat</strong></a>
                 <a href="#learn-regex"><strong>cat sat on the mat</strong></a>.
</pre>

### 5.5 المعدّلات المضمنة

بدلًا من إضافة راية بعد المحدد الختامي (delimiter)، تتيح معظم المحركات أيضًا
تفعيل معدّل داخل التعبير النمطي نفسه. ويفيد ذلك عندما يُمرَّر التعبير النمطي
كسلسلة نصية عادية، كما في ملف التهيئة مثلًا. ويُكتب
المعدّل المضمن (inline modifier) في بداية التعبير النمطي على شكل علامة
استفهام تليها حروف الراية داخل أقواس: <span dir="ltr">`(?i)`</span> أو <span dir="ltr">`(?m)`</span> أو <span dir="ltr">`(?s)`</span>، أو مجتمعةً كما في <span dir="ltr">`(?im)`</span>. فمثلًا، يعني
التعبير النمطي <span dir="ltr">`(?i)the`</span> ما يعنيه <span dir="ltr">`/the/i`</span> تمامًا.

<pre dir="ltr">
"/(?i)the/g" => <a href="#learn-regex"><strong>The</strong></a> fat cat sat on <a href="#learn-regex"><strong>the</strong></a> mat.
</pre>

ويمكن أيضًا تطبيق المعدّل على جزء من التعبير النمطي فقط، بكتابة ذلك الجزء بعد
النقطتين داخل الأقواس نفسها. فمثلًا، في التعبير النمطي <span dir="ltr">`(?i:t)he`</span> تُتجاهَل
حالة الأحرف في الحرف <span dir="ltr">`t`</span> فقط.

تدعم PCRE و Python و Java و <span dir="ltr">.NET</span> و Go المعدّلات المضمنة. أما JavaScript فلا
تدعم الصيغة <span dir="ltr">`(?i)`</span>، ولا تدعم الصيغة التي تُطبَّق على جزء من التعبير النمطي، مثل
<span dir="ltr">`(?i:t)he`</span>، إلا محركات JavaScript الحديثة. ويجب الانتباه أيضًا إلى أن الراية
العامة <span dir="ltr">`g`</span> لا يمكن كتابتها مضمنة، لأنها تخبر لغة البرمجة المضيفة بكيفية استخدام
التعبير النمطي بدلًا من تغيير ما يطابقه.

## 6. المطابقة الجشعة مقابل المطابقة الكسولة

افتراضيًا، يجري التعبير النمطي (regex) مطابقة جشعة (greedy)، أي أن المطابقة
تكون أطول ما يمكن. ويمكن استخدام <span dir="ltr">`?`</span> للمطابقة بطريقة كسولة (lazy)، أي أن
تكون المطابقة أقصر ما يمكن. وتوضع <span dir="ltr">`?`</span> مباشرة بعد محدد كمية، لذا فإن النسخ
الكسولة من <span dir="ltr">`*`</span> و <span dir="ltr">`+`</span> و <span dir="ltr">`?`</span> و <span dir="ltr">`{2,3}`</span> هي <span dir="ltr">`*?`</span> و <span dir="ltr">`+?`</span> و <span dir="ltr">`??`</span> و <span dir="ltr">`{2,3}?`</span>.

<pre dir="ltr">
"/(.*at)/" => <a href="#learn-regex"><strong>The fat cat sat on the mat</strong></a>.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/AyAdgJ/1)

<pre dir="ltr">
"/(.*?at)/" => <a href="#learn-regex"><strong>The fat</strong></a> cat sat on the mat.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/AyAdgJ/2)

تزداد فائدة المطابقة الكسولة عند استخدامها مع الراية العامة، لأن كل مطابقة
تنتهي حينئذ في أبكر موضع ممكن:

<pre dir="ltr">
"/(fa.*?at)/g" => The <a href="#learn-regex"><strong>fat cat</strong></a> sat on the mat and another <a href="#learn-regex"><strong>fat cat</strong></a> got jealous.
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/hxE4kq/1)

ومن دون <span dir="ltr">`?`</span> تطابق النسخة الجشعة كل شيء ابتداءً من أول <span dir="ltr">`fa`</span> وحتى آخر <span dir="ltr">`at`</span>،
كما يلي:

<pre dir="ltr">
"/(fa.*at)/g" => The <a href="#learn-regex"><strong>fat cat sat on the mat and another fat cat</strong></a> got jealous.
</pre>

## 7. المراجع الخلفية

يطابق المرجع الخلفي (backreference) النص نفسه الذي طابقته [مجموعة التقاط](#25-مجموعات-الالتقاط)
سابقًا. وتُرقَّم مجموعات الالتقاط من بداية التعبير النمطي إلى نهايته بدءًا من 1،
ولذلك يشير <span dir="ltr">`\1`</span> إلى النص الذي التقطته المجموعة الأولى، ويشير <span dir="ltr">`\2`</span> إلى النص
الذي التقطته المجموعة الثانية، وهكذا. فمثلًا، يعني التعبير النمطي <span dir="ltr">`([a-z])\1`</span>:
حرف صغير، يليه الحرف نفسه تمامًا مرة أخرى. وهو يعثر على كل الحروف المكررة.

<pre dir="ltr">
"/([a-z])\1/g" => Ha<a href="#learn-regex"><strong>pp</strong></a>ine<a href="#learn-regex"><strong>ss</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/5Nclso/1)

ويعني التعبير النمطي <span dir="ltr">`(\")(.*?)\1`</span>: علامة اقتباس مزدوجة، يليها أقل عدد ممكن من
المحارف، يليه ما طابقته المجموعة الأولى، وهو علامة الاقتباس المزدوجة الختامية.

<pre dir="ltr">
"/(\")(.*?)\1/" => He said <a href="#learn-regex"><strong>"She's beautiful"</strong></a>
</pre>

[اختبار التعبير النمطي](https://regex101.com/r/ykVPb4/1)

يمكن أيضًا استخدام المجموعات الملتقطة في النص البديل ضمن عملية بحث واستبدال،
حيث تُكتب عادةً <span dir="ltr">`$1`</span> و <span dir="ltr">`$2`</span> (أو <span dir="ltr">`\1`</span> و <span dir="ltr">`\2`</span>، بحسب اللغة). ففي JavaScript مثلًا،
يعيد <span dir="ltr">`"John Smith".replace(/(\w+)\s(\w+)/, "$2, $1")`</span> القيمة <span dir="ltr">`Smith, John`</span>.

## 8. التراجع الكارثي

تعمل معظم محركات التعابير النمطية بالتراجع (backtracking): فعندما تفشل إحدى
طرق مطابقة المدخل، يعود المحرك إلى الخلف ويجرب الطريقة الممكنة التالية. وهذا
سريع عادةً، لكن بعض التعابير النمطية يمكن مطابقتها مع المدخل نفسه بعدد هائل
من الطرق، وقد يجربها المحرك جميعًا قبل أن يستسلم. ويسمى هذا التراجع
الكارثي (catastrophic backtracking).

المثال الكلاسيكي هو التعبير النمطي <span dir="ltr">`^(a+)+$`</span> الذي يحتوي على محدد كمية داخل
مجموعة يكررها محدد كمية آخر. وعند تطبيقه على سلسلة نصية من المحارف <span dir="ltr">`a`</span> يليها
<span dir="ltr">`!`</span> لا يمكن أن يطابقها أبدًا، لكن المحرك يجرب أولًا كل طريقة ممكنة لتوزيع
المحارف <span dir="ltr">`a`</span> بين علامتي <span dir="ltr">`+`</span> الداخلية والخارجية. وكل حرف <span dir="ltr">`a`</span> إضافي يضاعف حجم
العمل: فمع 20 محرفًا <span dir="ltr">`a`</span> تأتي الإجابة فورًا، ومع 30 قد تستغرق عدة ثوانٍ، ومع
40 قد تستغرق ساعات.

<pre dir="ltr">
"^(a+)+$" => aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!
</pre>

وإذا طُبّق مثل هذا التعبير النمطي على مدخلات قادمة من مستخدم، فقد تُبقي سلسلة
نصية قصيرة واحدة الخادم مشغولًا لوقت طويل جدًا. ويُعرف هذا النوع من الهجمات
باسم حجب الخدمة بالتعابير النمطية (Regular expression Denial of Service،
واختصاره [ReDoS](https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS))،
ولتجنب ذلك:

* تجنُّب وضع محدد كمية على مجموعة تنتهي هي نفسها بمحدد كمية، مثل <span dir="ltr">`(a+)+`</span> أو
  <span dir="ltr">`(.*a)*`</span>. ففي هذا المثال يطابق <span dir="ltr">`a+`</span> السلاسل النصية نفسها التي يطابقها
  <span dir="ltr">`(a+)+`</span> تمامًا.
* التأكد من أن بدائل المجموعة المكررة لا يمكن أن تطابق النص نفسه، على خلاف
  <span dir="ltr">`(a|aa)+`</span>.
* تحديد طول المدخل قبل تطبيق التعبير النمطي.
* النظر، مع المدخلات غير الموثوقة، في استخدام محرك لا يعتمد التراجع ويعمل
  دائمًا في زمن خطي، مثل RE2 أو محركي Go و Rust. ولا تدعم هذه المحركات المراجع
  الخلفية ولا التحققات المحيطة.

## 9. التمارين

يُنصح بمحاولة كتابة تعبير نمطي لكل مهمة من المهام التالية قبل الاطلاع على
الحل. وغالبًا ما يوجد أكثر من جواب صحيح.

**1.** مطابقة الكلمة <span dir="ltr">`cat`</span> فقط حين تكون كلمة قائمة بذاتها.

<pre dir="ltr">
The <a href="#learn-regex"><strong>cat</strong></a> sat on the concatenation with another <a href="#learn-regex"><strong>cat</strong></a>.
</pre>

<details>
<summary>الحل</summary>

يستخدم التعبير <span dir="ltr">`\bcat\b`</span> [حدود الكلمة](#283-حدود-الكلمات) عند كل من طرفيها، ولذلك لا
تُطابَق <span dir="ltr">`cat`</span> الواقعة داخل <span dir="ltr">`concatenation`</span>.

</details>

**2.** التحقق من أن سلسلة نصية هي رمز لون سداسي عشري: المحرف <span dir="ltr">`#`</span> يليه ثلاثة
أرقام سداسية عشرية بالضبط أو ستة بالضبط. وينبغي قبول <span dir="ltr">`#1a2b3c`</span> و <span dir="ltr">`#FFF`</span>،
ورفض <span dir="ltr">`#12`</span> و <span dir="ltr">`#1234`</span> و <span dir="ltr">`#12345g`</span> و <span dir="ltr">`1a2b3c`</span>.

<details>
<summary>الحل</summary>

يجمع التعبير <span dir="ltr">`^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6})$`</span> بين [المراسي](#28-المراسي)
و [مجموعات المحارف](#22-مجموعات-المحارف) و [الأقواس المعقوصة](#24-الأقواس-المعقوصة) و [التناوب](#26-التناوب).
وتضمن المراسي ألا يأتي شيء قبل رمز اللون أو بعده. ويجدر التذكير، كما
في [2.8.2](#282-علامة-الدولار)، بأن <span dir="ltr">`$`</span> في كثير من المحركات ما زال يقبل فاصل سطر في نهاية
السلسلة النصية تمامًا. ولاستبعاد ذلك، يُستبدل <span dir="ltr">`$`</span> بالمرساة <span dir="ltr">`\z`</span>، وفي Python
يُستبدل بالمرساة <span dir="ltr">`\Z`</span>.

</details>

**3.** التحقق من أن سلسلة نصية لها صيغة تاريخ مكتوب على الشكل <span dir="ltr">`YYYY-MM-DD`</span>.
وينبغي قبول <span dir="ltr">`2024-06-30`</span>، ورفض <span dir="ltr">`2024-6-30`</span> و <span dir="ltr">`24-06-30`</span> و <span dir="ltr">`2024/06/30`</span>.

<details>
<summary>الحل</summary>

يستخدم التعبير <span dir="ltr">`^\d{4}-\d{2}-\d{2}$`</span> [الاختصار](#3-مجموعات-المحارف-المختصرة) <span dir="ltr">`\d`</span> للدلالة على الرقم.
ويُلاحظ أنه يتحقق من الصيغة فقط، ولذلك يقبل أيضًا <span dir="ltr">`2024-99-99`</span>. وكما في التمرين
السابق، يُستخدم <span dir="ltr">`\z`</span> بدلًا من <span dir="ltr">`$`</span> إذا كان يجب رفض فاصل السطر في نهاية السلسلة
النصية.

</details>

**4.** العثور على جميع الأسعار دون المحرف <span dir="ltr">`$`</span> الذي يسبقها.

<pre dir="ltr">
Coffee costs $<a href="#learn-regex"><strong>4.50</strong></a>, tea costs $<a href="#learn-regex"><strong>3</strong></a> and 12 cookies cost $<a href="#learn-regex"><strong>10.88</strong></a>.
</pre>

<details>
<summary>الحل</summary>

يستخدم التعبير <span dir="ltr">`(?<=\$)\d+(\.\d{2})?`</span> [التحقق الخلفي الإيجابي](#43-التحقق-الخلفي-الإيجابي)
لاشتراط وجود <span dir="ltr">`$`</span> دون تضمينه في المطابقة، ولهذا لا يُطابَق العدد <span dir="ltr">`12`</span>. وتجعل
المجموعة التي تليها <span dir="ltr">`?`</span> السنتات اختيارية.

</details>

**5.** العثور على الكلمات التي كُتبت مرتين متتاليتين عن طريق الخطأ.

<pre dir="ltr">
It was <a href="#learn-regex"><strong>the the</strong></a> best of times, it <a href="#learn-regex"><strong>was was</strong></a> the worst of times.
</pre>

<details>
<summary>الحل</summary>

يلتقط التعبير <span dir="ltr">`\b(\w+)\s+\1\b`</span> كلمة في مجموعة، ويستخدم
[المرجع الخلفي](#7-المراجع-الخلفية) <span dir="ltr">`\1`</span> لاشتراط وجود الكلمة نفسها مرة أخرى بعد مسافة
بيضاء واحدة أو أكثر.

</details>

**6.** مطابقة كل وسم HTML على حدة.

<pre dir="ltr">
<a href="#learn-regex"><strong>&lt;b></strong></a>bold<a href="#learn-regex"><strong>&lt;/b></strong></a> and <a href="#learn-regex"><strong>&lt;i></strong></a>italic<a href="#learn-regex"><strong>&lt;/i></strong></a>
</pre>

<details>
<summary>الحل</summary>

يستخدم التعبير <span dir="ltr">`<.+?>`</span> محدد كمية [كسولًا](#6-المطابقة-الجشعة-مقابل-المطابقة-الكسولة). أما التعبير الجشع <span dir="ltr">`<.+>`</span>
فسينتج مطابقة واحدة من أول <span dir="ltr">`<`</span> إلى آخر <span dir="ltr">`>`</span>. وثمة حل آخر هو <span dir="ltr">`<[^>]+>`</span> الذي
يستخدم [مجموعة محارف منفية](#221-مجموعات-المحارف-المنفية).

ولا يصلح الحلان إلا للترميز البسيط كالمثال السابق. وفي وسم مثل
<span dir="ltr">`<a title="1 > 0">`</span> يتوقف الحلان عند <span dir="ltr">`>`</span> داخل السمة. ولمعالجة HTML الحقيقي
يُنصح باستخدام محلل HTML (HTML parser) بدلًا من التعبير النمطي.

</details>

## قراءات إضافية

تنبع التعابير النمطية من نظرية اللغات الشكلية. فالتعبير النمطي بمعناه الأصلي
الرياضي يصف [لغة منتظمة](https://en.wikipedia.org/wiki/Regular_language)،
ويمكن تحويل هذا التعبير إلى آلة حالات منتهية (finite automaton) تتحقق من أي
مدخل في زمن يتناسب مع طول المدخل. وتتجاوز المراجع الخلفية هذه النظرية: فبها
يمكن لتعبير نمطي أن يصف لغات غير منتظمة، ولا يمكن التحقق منها بآلة حالات
منتهية. وهذا أحد أسباب استخدام معظم المحركات للتراجع بدلًا من ذلك.

* المقال [Regular Expression Matching Can Be Simple And Fast](https://swtch.com/~rsc/regexp/regexp1.html)
  من تأليف Russ Cox يشرح كيف تُستخدم آلات الحالات المنتهية في مطابقة التعابير
  النمطية.
* الموقع [Regular-Expressions.info](https://www.regular-expressions.info/) مرجع
  مفصل يغطي أيضًا الفروق بين المحركات، مثل الفروق في [Unicode](https://www.regular-expressions.info/unicode.html)
  و [فئات محارف POSIX](https://www.regular-expressions.info/posixbrackets.html)
  و [التراجع الكارثي](https://www.regular-expressions.info/catastrophic.html).
* يتيح الموقع [regex101](https://regex101.com) اختبار التعابير النمطية وتصحيح
  أخطائها، ويشرح كل جزء منها.

## المساهمة

* فتح طلب سحب (pull request) يتضمن تحسينات
* مناقشة الأفكار في المشكلات (issues)
* المساعدة في التعريف بالمشروع

## الترخيص

ترخيص MIT &copy; Zeeshan Ahmad

</div>
