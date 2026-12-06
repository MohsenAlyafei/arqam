<p align="center">
  <img src="images/ArqamLogo_2_128.png" width="96" height="96" alt="Arqam logo">
</p>

<h1 align="center">Arqam (أرقام) — Numbers in Words</h1>

<p align="center">© 2020–2026 Mohsen Alyafei</p>

<p align="center">
  Currency amounts, numbers (cardinals and ordinals), dates, and times in grammatically correct words — in both <strong>Arabic</strong> and <strong>English</strong>.<br><br>
  The Arabic output includes full <em>i'rab</em> (إعراب) and <em>tashkeel</em> (تشكيل), and Arabic words can be parsed back into numbers.<br><br>
  <em>Tafqeet</em> (تفقيط, also spelled <em>tafqit</em> or <em>tafgeet</em>) in JavaScript: the successor to <code>tafqit</code> and <code>nArabicWords</code>.<br><br>
  Pure JavaScript · Zero dependencies · No network · MIT Licence
</p>


<p align="center">
  <a href="https://arqampro.com"><b>Try it online</b></a> ·
  <a href="https://arqampro.com/docs/manual.html"><b>Manual</b></a> ·
  <a href="https://arqampro.com/docs/playground.html"><b>Playground</b></a> ·
  <a href="https://arqampro.com/download/"><b>Download</b></a> ·
  <a href="https://arqampro.com/docs/golden.html"><b>Golden Book</b></a> ·
  <a href="https://arqampro.com/tafqeet/"><b>Currencies</b></a>
</p>

<p align="center">
  <img alt="licence MIT" src="https://img.shields.io/badge/licence-MIT-blue">
  <img alt="no dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="ES module" src="https://img.shields.io/badge/module-ES%20(.mjs)-informational">
  <img alt="TypeScript types" src="https://img.shields.io/badge/types-included-informational">
</p>

<p align="center"><img src="images/readme/banner.png" width="820" alt="Arqam writes 1250.50 Saudi riyals in Arabic words with full tashkeel, coloured by role"></p>

## Arabic numbers in words, written the way a grammarian would

Cheques, invoices, contracts and certificates need amounts in words that are *right*, not almost right.
Arqam writes them with the correct gender, number and case every time, and is checked against the Golden Book's **350,100 entries** (314,028 number forms and 36,072 currency-amount forms). The successor of tafqit and nArabicWords.

| Why Arqam | What you get |
|---|---|
| **Correct&nbsp;Arabic,&nbsp;every&nbsp;time** | Gender agreement for 3–10, the dual, all three cases of إعراب (rafʿ, naṣb and jarr) and tashkeel at six levels, from none to full, checked against the Golden Book's 350,100 entries (314,028 number forms and 36,072 currency-amount forms) |
| **Ready&nbsp;for&nbsp;cheques&nbsp;and&nbsp;invoices** | 188 currencies with their subunits, «فقط … لا غير», the legal wording, and the same amount in English |
| **No&nbsp;size&nbsp;limit** | Whole numbers of any length and decimals with as many places as you need; the benchmark writes numbers of up to 1,000,000 digits |
| **More&nbsp;than&nbsp;amounts** | Ordinals up to 999,999, Hijri and Gregorian dates, times and fractions |
| **Words&nbsp;back&nbsp;to&nbsp;numbers** | `arqam/ar-fromWords` reads Arabic amounts back into figures, to check a document, including local dialects: «ألفين وخمسمية» as 2500 |
| **Explains&nbsp;its&nbsp;own&nbsp;grammar** | `arqam/ar-explain` gives each word's case (الإعراب), the reason and the rule: for schools, students and proofreaders |
| **Units&nbsp;of&nbsp;measure** | `arqam/ar-units`: 304 units, by their international or Arabic names |
| **Arabic&nbsp;and&nbsp;English** | `arqam/en` writes the same amount in UK or US English, for bilingual documents |
| **The&nbsp;Golden&nbsp;Book** | A free reference of Arabic number and amount words: 7,934 numbers in every gender and case, with no marks, the tanween alif or full tashkeel, with and without the legal form, as JSON: 350,100 entries (314,028 number forms and 36,072 currency-amount forms). Use it to test any tafqeet engine, in any programming language: [golden/](golden/) · [see it online](https://arqampro.com/docs/golden.html) |
| **Light&nbsp;and&nbsp;private** | Pure JavaScript, no dependencies, nothing sent over the network, TypeScript types, MIT licence |

**Try it in ten seconds:**

```js
import arqam from "arqam";
arqam("1250.50", "EGP");
// ألف ومائتان وخمسون جنيهًا مصريًا، وخمسون قرشًا
```

<p align="left"><img src="images/readme/example-egp.png" width="690" alt="arqam(&quot;1250.50&quot;, &quot;EGP&quot;) in coloured Arabic words"></p>

Or use it online, free and with nothing to install, at **[arqampro.com](https://arqampro.com)**.

### One library, one engine per language

```js
import arqam from "arqam";
import "arqam/en";   // English: adds itself to arqam, so it needs no name

arqam("1250.50", "ar-SA", {style: "currency", currency: "SAR"});
// ألف ومائتان وخمسون ريالًا سعوديًا، وخمسون هللةً

arqam("1250.50", "en-US", {style: "currency", currency: "SAR"});
// One thousand two hundred fifty Saudi riyals, and fifty halalahs

arqam(1250);   // ألف ومائتان وخمسون

// a BigInt, for whole numbers beyond a JavaScript number's exact range:
arqam(9007199254740993n, "SAR");
// تسعة كوادرليونات وسبعة تريليونات ومائة وتسعة وتسعون مليارًا ومائتان وأربعة وخمسون مليونًا وسبعمائة وأربعون ألفًا وتسعمائة وثلاثة وتسعون ريالًا سعوديًا
```

<p align="left"><img src="images/readme/example-big.png" width="690" alt="Arqam: arqam(9007199254740993n, &quot;SAR&quot;), in coloured words"></p>

`arqam` is shaped as JavaScript's `Intl`: `arqam.toWords(n, locales, options)` is `n.toLocaleString(locales, options)`
in words, and `new arqam.NumberFormat(locales, options)` is `Intl.NumberFormat`. `arqam(n, locales, options)` is the
same as `arqam.toWords`, and a currency code in place of the locale makes the number an amount (`arqam(n, "QAR")`, the same as `arqam(n, {currency: "QAR"})`):

```js
arqam("1250.50", "DZD");   // ألف ومائتان وخمسون دينارًا جزائريًا، وخمسون سنتيمًا

arqam("2", "DZD");   // ديناران جزائريان

arqam("2", "DZD", {prefix: "فقط", suffix: "لا غير"});   // فقط ديناران جزائريان اثنان لا غير
```

<p align="left"><img src="images/readme/example-dzd.png" width="690" alt="arqam(&quot;2&quot;, &quot;DZD&quot;) in coloured Arabic words"></p>

«واحد/اثنان» after the noun is written only in the legal form and the cheque form («فقط … لا غير»), where the number
is said twice; `emphasisOneTwo: "on"` writes it always.

The locale chooses the language, and
Intl's option names, defaults and methods are kept; Arqam's own options sit beside them.

> [!NOTE]
> **Arqam 2 is the latest library.** Version `1.1.2` on npm was my earlier 2020 release (`arqam@1`); if you use it, stay
> on `arqam@1`. Version 2 (`arqam`) brings the full `arqamAR` grammar engine, `arqam/ar-fromWords` and `arqam/ar-explain`.

<p align="center">
  <a href="https://arqampro.com"><img src="images/page-preview.png" width="820" alt="The Arqam page at arqampro.com: a number typed in, its words, and the options"></a><br>
  <sub>The Arqam page at <a href="https://arqampro.com">arqampro.com</a> uses this library. Everything it does, your code can do.</sub>
</p>

## Contents

| **Get started** | **The Arabic engine** | **Languages and more** |
|:---|:---|:---|
| [Why Arqam](#why-arqam)<br>[Why not ask an AI model?](#why-not-ask-an-ai-model-to-do-the-job)<br>[Install](#install)<br>[Quick start](#quick-start)<br>[Recipes](#recipes)<br>[Command line](#command-line)<br>[Web API](#web-api-tafqeet-from-any-program) | [The engine (arqamAR)](#the-arabic-engine-arqamar)<br>[Specifications](#specifications)<br>[The calls](#the-calls)<br>[Options](#options)<br>[The Intl-style formatter](#the-intl-style-formatter)<br>[Units of measure](#units-of-measure)<br>[Regions and time zones](#regions-and-time-zones)<br>[Approximate quantities](#approximate-quantities)<br>[Words back to numbers](#words-back-to-numbers)<br>[Explain the grammar](#explain-the-grammar)<br>[Eastern and Western digits](#arabic-eastern-and-arabic-western-numbers) | [Languages](#languages)<br>[Two languages at once](#two-languages-at-once)<br>[Documents: cheques, invoices …](#documents-cheques-invoices-receipts-contracts)<br>[Adding a language](#adding-a-language)<br>[TypeScript, browsers and size](#typescript-browsers-node-and-size)<br>[Documentation and online tools](#documentation-and-online-tools)<br>[This repository](#this-repository)<br>[Licence and author](#licence-and-author) |

<!-- gen:why -->
## Why Arqam

Many tools and libraries convert numbers into Arabic words, yet most get the grammar wrong; from the gender polarity of numbers (التذكير والتأنيث) for three (3) through ten (10) to the dual form (المثنى), case endings (الإعراب), and scale words.

Arqam (أرقام, meaning "numbers") was built to ensure that every amount on a cheque, invoice, or contract is written in accurate, formal Arabic (التفقيط), completely free for everyone.

### Key technical advantages

- **Classical Arabic grammar (naḥw and ṣarf)**
  - **Gender and the counted noun:** 1 and 2 agree with the noun, 3 to 10 take the opposite gender, and the compounds 11 to 19 and 21 to 99 follow their own rules.
  - **Case (إعراب):** nominative, accusative and genitive. The dual drops its ن in iḍāfa (ألفا ريال, not ألفان ريال), and the تمييز after 11 to 99 is accusative.
  - **Spelling and marks:** more than 60 options, among them tashkeel from none to full, مائة or مئة, the Arabic (مليار), short (بليون) and long scales, and the cheque form «فقط … لا غير».
- **188 currencies, exact amounts:** each with its unit and sub-unit, decimal places, gender and plurals. Amounts are read as text or BigInt, so there is no floating-point error, and there is no limit on the size of a number.
- **More than amounts:** ordinals, approximate quantities (قرابة، ما يزيد على، أقل من، بضعة، نيّف), Hijri and Gregorian dates, times and fractions. Arabic words read back into digits (`arqam/ar-fromWords`), and the إعراب of every word (`arqam/ar-explain`).
- **No dependencies, runs anywhere:** ES modules for the browser (also straight from jsDelivr), Node, Deno and bundlers; Arabic built in, English as `arqam/en`.
- **Checked against the Golden Book:** 350,100 entries (314,028 number forms and 36,072 currency-amount forms).

<!-- /gen:why -->

## Why not ask an AI model to do the job?

AI models are useful for many things, but an amount in words for a cheque or a contract is not one of them. Asked for
"432,215.750 KWD in the accusative, with full tashkeel", a model:

- **is not always right**: a wrong gender, case or tanween looks just as fluent as the right one;
- **is not always the same**: the words can change from one request, model or version to the next;
- **is hard to check**: it does not show the rule behind each word;
- **is slow and online**: each answer is a network call that takes seconds;
- **sends your data away**: the amount, and often the payee, goes to a third party.

Arqam runs locally, in microseconds, on fixed grammar rules: the same input gives the same words on every machine,
and `arqam/ar-explain` shows the rule behind each word.

**With arqam you get the same result every time for the same input and options, which is exactly what you want for cheques, invoices, contracts, and legal documents.**

```js
arqam.toWords("432215.750", "KWD", {ierab: "nasb", tashkeel: "full"});
// أَرْبَعَمِائَةٍ وَاثْنَيْنِ وَثَلَاثِينَ أَلْفًا وَمِائَتَيْنِ وَخَمْسَةَ عَشَرَ دِينَارًا كُوَيْتِيًّا، وَسَبْعَمِائَةٍ وَخَمْسِينَ فِلْسًا
```

<p align="left"><img src="images/readme/example-kwd.png" width="690" alt="Arqam: 432215.750 Kuwaiti dinars with full tashkeel, in coloured words"></p>

## Install

```
npm install arqam
```

ES module only (`.mjs`), for browsers, Node 14.13+, Deno and bundlers.

From CommonJS use
`const {default: arqam} = await import("arqam");`.

TypeScript declarations are included.

The modules are minified, each under a banner with its version and licence; the readable source is in `src/` on GitHub.

`dist/SRI.txt` has an integrity hash for every module.

**In a web page, from a CDN.** jsDelivr serves the latest version of the npm package, so fixes and new features
arrive by themselves; every new version of Arqam stays backward compatible. To keep one exact version, write
`arqam@2.0.3` in the address.

```html
<script type="module">
  import arqam from "https://cdn.jsdelivr.net/npm/arqam/dist/arqamAR.mjs";
  import "https://cdn.jsdelivr.net/npm/arqam/dist/arqamEN.mjs";   // English, if wanted
  document.body.textContent = arqam("1250.50", "SAR");
</script>
```

For every part, an import map gives the page the same names as npm (`"arqam"`, `"arqam/en"`, `"arqam/ar-fromWords"`,
`"arqam/ar-explain"`, `"arqam/ar-units"`, `"arqam/en-fromWords"`); the parts import `./arqamAR.mjs` (or `./arqamEN.mjs`) beside
them, so all share one library:

```html
<script type="importmap">
{"imports": {
  "arqam":               "https://cdn.jsdelivr.net/npm/arqam/dist/arqamAR.mjs",
  "arqam/en":            "https://cdn.jsdelivr.net/npm/arqam/dist/arqamEN.mjs",
  "arqam/ar-fromWords":  "https://cdn.jsdelivr.net/npm/arqam/dist/arqamAR-fromWords.mjs",
  "arqam/ar-explain":    "https://cdn.jsdelivr.net/npm/arqam/dist/arqamAR-explain.mjs",
  "arqam/ar-units":      "https://cdn.jsdelivr.net/npm/arqam/dist/arqamAR-units.mjs",
  "arqam/en-fromWords":  "https://cdn.jsdelivr.net/npm/arqam/dist/arqamEN-fromWords.mjs"
}}
</script>
<script type="module">
  import arqam from "arqam";
  import "arqam/en";   // English: adds itself to arqam (nothing to name)
  import wordsToNumbers from "arqam/ar-fromWords";   // words back to numbers
  import arqamARExplain from "arqam/ar-explain";   // the grammar of each word
  import "arqam/ar-units";   // units of measure: adds itself to arqam.NumberFormat

  arqam("1250.50", "SAR");   // in Arabic words

  arqam("1250.50", "en-GB", {currency: "SAR"});   // in English words

  wordsToNumbers("ألفان وخمسمائة ريال");   // the number back

  arqamARExplain("1250.50", {currency: "SAR"}).words;   // each word, with its grammar

  new arqam.NumberFormat("ar", {style: "unit", unit: "kilometer"}).format(12.5);
</script>
```

Take only the lines you need. `arqam/en` and `arqam/ar-units` have no `from`: importing them adds English and the units
to `arqam`, so there is nothing to name. To check the files, give the exact version (`arqam@2.0.3`) and add an
`"integrity"` entry to the import map with the hashes in `dist/SRI.txt`.

**Without npm**, take the files from [`dist/`](dist/) in this repository or from the [download page](https://arqampro.com/download/),
or load the plain scripts in [`src/`](src/) with a `<script>` tag:

```html
<script src="arqamAR.js"></script>            <!-- the library: window.arqam, and its Arabic engine window.arqamAR -->
<script src="arqamEN.js"></script>            <!-- optional: English, by its locale ("en-GB") -->
<script src="arqamAR-fromWords.js"></script> <!-- optional: words back to numbers -->
<script src="arqamAR-explain.js"></script>        <!-- optional: «اشرح» -->
<script src="arqamAR-units.js"></script>          <!-- optional: NumberFormat style "unit" -->
```

## Quick start

```js
import arqam from "arqam";
import "arqam/en";   // English: adds itself to arqam, so it needs no name

arqam("1250.50", "ar-SA", {style: "currency", tashkeel: "full", prefix: "فقط", suffix: "لا غير", brackets: "end", numberingSystem: "latn"});
// فَقَطْ أَلْفٌ وَمِائَتَانِ وَخَمْسُونَ رِيَالًا سُعُودِيًّا، وَخَمْسُونَ هَلَلَةً لَا غَيْرْ (1,250.50 SAR)

arqam.toDate("18/11/2026", {calendar: "both", style: "compact"});
// 18 نوفمبر 2026م، الموافق 8 جمادى الآخرة 1448هـ

arqam.toDate("18/11/2026", {calendar: "both", tashkeel: "full"});
// الثَّامِنَ عَشَرَ مِنْ شَهْرِ نُوفَمْبِرَ لِعَامِ أَلْفَيْنِ وَسِتَّةٍ وَعِشْرِينَ لِلْمِيلَادِ، الْمُوَافِقُ الثَّامِنَ مِنْ شَهْرِ جُمَادَى الْآخِرَةِ لِعَامِ أَلْفٍ وَأَرْبَعِمِائَةٍ وَثَمَانِيَةٍ وَأَرْبَعِينَ لِلْهِجْرَةِ

arqam("1250.50", "en-GB", {style: "currency", currency: "QAR", only: "end", brackets: "end"});
// One thousand two hundred and fifty Qatari riyals, and fifty dirhams only (QAR 1,250.50)

arqam("1.23456");   // واحد، ومائتان وخمسة وثلاثون جزءًا من الألف

arqam("1.005", "ar-QA", {style: "currency"});   // ريال قطري، ودرهم

arqam("1.005", "ar-QA", {style: "currency", roundingMode: "trunc"});   // ريال قطري

arqam("5", {signDisplay: "always"});   // موجب خمسة
```

<p align="left"><img src="images/readme/example-date.png" width="690" alt="Arqam: 18/11/2026 in words with its Hijri date, in full tashkeel and in the compact form"></p>

As JavaScript's `Intl.NumberFormat`, one `arqam.NumberFormat` writes every language: the locale chooses it.
`toWords` gives the words of its `format`; `formatToParts`, `formatRange`, `formatRangeToParts` and `resolvedOptions`
are there too.

```js
new arqam.NumberFormat("ar-QA", {style: "currency", currency: "QAR"}).format(1250.5);
// ألف ومائتان وخمسون ريالًا قطريًا، وخمسون درهمًا

new arqam.NumberFormat("en-GB", {style: "currency", currency: "QAR"}).format(1250.5);
// One thousand two hundred and fifty Qatari riyals, and fifty dirhams
```

Pass amounts as text (`"1250.50"`): a JS number keeps only about 16 significant digits.

The rounding is Intl's, half up: 3 places for a number, the currency's minor unit for an amount, and a whole number
for a percentage. `maximumFractionDigits` and `roundingMode: "trunc"` change it. The Arabic engine called directly
(`arqamAR.toWords`) cuts instead, unless you give `rounding: "on"`.

Each language has its own options beside Intl's: see
[Arabic](#the-arabic-engine-arqamar) and [English](en/README.md).

### More Arabic examples

```js
import arqam from "arqam";

arqam("1250.50", "MAD");   // ألف ومائتان وخمسون درهمًا مغربيًا، وخمسون سنتيمًا
```

<p align="left"><img src="images/readme/example-mad.png" width="690" alt="arqam(&quot;1250.50&quot;, &quot;MAD&quot;) in coloured Arabic words"></p>

```js
arqam("250750.25", "IQD");
// مائتان وخمسون ألفًا وسبعمائة وخمسون دينارًا عراقيًا، ومائتان وخمسون فلسًا
```

<p align="left"><img src="images/readme/example-iqd.png" width="690" alt="arqam(&quot;250750.25&quot;, &quot;IQD&quot;) in coloured Arabic words"></p>

```js
arqam("3", "LBP");   // ثلاث ليرات لبنانية
```

<p align="left"><img src="images/readme/example-lbp.png" width="690" alt="arqam(&quot;3&quot;, &quot;LBP&quot;) in coloured Arabic words"></p>

```js
arqam("11", "SDG");   // أحد عشر جنيهًا سودانيًا
```

<p align="left"><img src="images/readme/example-sdg.png" width="690" alt="arqam(&quot;11&quot;, &quot;SDG&quot;) in coloured Arabic words"></p>

And more:

```js
arqam("1250.50", "DZD", {prefix: "فقط", suffix: "لا غير"});
// فقط ألف ومائتان وخمسون دينارًا جزائريًا، وخمسون سنتيمًا لا غير
arqam.toWords("2000000", "DZD", {ierab: "jarr"});   // مليوني دينار جزائري

arqam.toWords("2500"   , "LBP", {approx: "about"});   // قرابة ألفين وخمسمائة ليرة لبنانية

arqam.toWords("1500"   , "ar-IQ", {style: "currency"});   // ألف وخمسمائة دينار عراقي

arqam.toWords("101000" , {legal: "full"});   // مائة ألف وألف

arqam.toWords("21"     , {style: "ordinal", ordinal: "feminine"});   // الحادية والعشرون

arqam.toWords("25%");   // خمسة وعشرون بالمائة

"في " + arqam.toDate("26/11/2026", {ierab: "jarr"});
// في السادس والعشرين من شهر نوفمبر لعام ألفين وستة وعشرين للميلاد

arqam.toTime("15:45");   // الساعة الثالثة وخمس وأربعون دقيقةً عصرًا

arqam.toTime("15:45", {timeParts: "on"});   // الساعة الرابعة إلا الربع عصرًا

arqam.toFraction("3 1/2");   // ثلاثة ونصف

arqam.toFraction("3/4");   // ثلاثة أرباع
```

<p align="left"><img src="images/readme/example-time.png" width="690" alt="Arqam: the time 15:45 as a quarter to four, in coloured words"></p>

Arabic-Western and Arabic-Eastern numbers are both accepted, with `-` before and `%` after.

## Recipes

One call for each common task.

```js
import arqam from "arqam";
import "arqam/en";       // English: adds itself to arqam
import "arqam/ar-units";    // units of measure: adds itself to arqam.NumberFormat
import wordsToNumbers from "arqam/ar-fromWords";

// a cheque: the legal form, «فقط … لا غير» and the figure
arqam("15400.75", "QAR", {legal: "auto", prefix: "فقط", suffix: "لا غير", brackets: "end"});
// فقط خمسة عشر ألفًا وأربعمائة ريال قطري، وخمسة وسبعون درهمًا لا غير (15,400.75 QAR)

// a bilingual invoice
arqam.toBilingual("1250.50", "SAR").en;
// One Thousand Two Hundred and Fifty Saudi Riyals, and Fifty Halalahs Only

// the case after a verb or a preposition: دفعتُ …
arqam("2000", "SAR", {ierab: "nasb"});   // ألفي ريال سعودي

// a date in both calendars
arqam.toDate("23/11/2026", {calendar: "both"});
// الثالث والعشرون من شهر نوفمبر لعام ألفين وستة وعشرين للميلاد، الموافق الثالث عشر من شهر جمادى الآخرة لعام ألف وأربعمائة وثمانية وأربعين للهجرة

// a time, an ordinal, an approximate amount, a unit
arqam.toTime("15:45");   // الساعة الثالثة وخمس وأربعون دقيقةً عصرًا

arqam("21", {ordinal: "feminine"});   // الحادية والعشرون

arqam("125", "MAD", {approx: "plus"});   // مائة ونيّف وعشرون درهمًا مغربيًا

new arqam.NumberFormat("ar", {style: "unit", unit: "kilometer-per-hour"}).format(120);
// مائة وعشرون كيلومترًا في الساعة

// words back to a number, dialect included
wordsToNumbers("ألفين وخمسمية ريال");   // 2500 ريال
```

## Command line

Arqam works from a terminal too, with nothing to install: `npx` fetches it the first time. It needs Node.js 14.13 or
later, has no dependencies, and never uses the network, so Python, PHP, shell scripts and Excel macros can call it.

```sh
npx arqam 1250.50 QAR
# ألف ومائتان وخمسون ريالًا قطريًا، وخمسون درهمًا

npx arqam 1250.50 QAR --lang en
# One thousand two hundred fifty Qatari riyals, and fifty dirhams

npx arqam 1250.50 QAR --tashkeel full                       # any option of the library: --name value
npx arqam both 1250.50 QAR                                  # Arabic and English, one line each
npx arqam cheque 15400.75 QAR --payee "Gulf Trading Co." --lang en
npx arqam read "ألف ومائتان وخمسون ريالا"                     # 1250
npx arqam verify "ألف ومائتان وخمسون ريالا قطريا" 1250        # exit code 0: the words say the figure
npx arqam explain 21                                        # the grammar of each word
```

Many numbers at once, one per line (`1250.50`, or `7.5,USD` with its own currency), from a file or a pipe, as text,
CSV, TSV or JSON; there is one line out for each line in, and a line that fails is empty with its reason on stderr:

```sh
npx arqam QAR --file amounts.txt --format csv > words.csv
```

To keep it: `npm install -g arqam`, then `arqam …`. `arqam --help` lists every command. Exit codes: 0 done, 1 an
error, 2 `verify` found other words. The manual's chapter [The command line](https://arqampro.com/docs/manual.html#cli)
has every command with its output.

## Web API: tafqeet from any program

> [!TIP]
> **In JavaScript, use the library itself**, not the API: it needs no internet and no server, it is faster, and
> nothing you write leaves your device.

Arqam also answers over the web at **`https://api.arqampro.com`**, free and with no key, for programs that do not run
JavaScript: Excel, Python, PHP, C# and no-code tools.

```text
https://api.arqampro.com/v1/words?n=1250.50&currency=SAR
```

```json
{ "input": "1250.50", "words": "ألف ومائتان وخمسون ريالًا سعوديًا، وخمسون هللةً", "version": "2.00" }
```

`version` is the Arabic engine's version (`arqamEngine` in `package.json`), not the npm package's.

| Call | Gives |
|---|---|
| `/v1/words?n=…` | a number or amount in Arabic words |
| `/v1/bilingual?n=…&currency=…` | Arabic and English at once, in the cheque form |
| `/v1/english?n=…` | a number or amount in English words |
| `/v1/date?d=23/11/2026` | a date in words (`calendar=g`, `h` or `b`) |
| `/v1/time?t=15:45` | a time in words |
| `/v1/fraction?f=3%2F4` | a fraction in words (`fractionForm`, `fractionOf=…` for «ثلثا المبلغ») |
| `/v1/value?text=…` | Arabic words back to their number (`fractions=on`: «ثلاثة أرباع» → `3/4`) |
| `/v1/english-value?text=…` | English words back to their number (three quarters → `0.75`; `ordinals=on`: twenty-first → `21`; `fractions=on`: a half → `0.5`) |
| `/v1/explain?n=…` | the إعراب of each word |

The options are the library's own (`currency`, `tashkeel`, `ierab`, `legal`, `wordOrder` …); `format=text` gives the
words alone. Excel for Windows, with the amount in A2:

```text
=WEBSERVICE("https://api.arqampro.com/v1/words?n="&A2&"&currency=SAR&format=text")
```

```python
import requests
r = requests.get("https://api.arqampro.com/v1/words", params={"n": "1250.50", "currency": "SAR"})
print(r.json()["words"])
```

Every call, its options and examples for PHP, C# and curl: [the API page](https://arqampro.com/en/tafqeet/api/).

## The Arabic engine (arqamAR)

Arabic is the default language. The default export (`arqam`) and the named export (`arqamAR`) give the same calls and
the same Arabic words:

```js
import arqam from "arqam";
// or
import {arqamAR} from "arqam";
```

It writes cardinals and ordinals by the rules of Arabic grammar. The numbers 3 to 10 take the opposite gender of the
counted noun. The dual loses its ن in iḍāfa (مائتا ألف، ألفا ريال). Every number takes the three cases, and the counted
noun takes its four forms: singular, dual, plural, and the accusative singular after 11 to 99. Ordinals run to 999,999
and follow the Basran rule for iḍāfa (مائة الألف، مائتا الألف).

**What's new since `arqam@1`:** the three cases, ordinals to 999,999, six tashkeel modes, words back to numbers
(`arqam/ar-fromWords`) and the grammar of each word (`arqam/ar-explain`).

## Specifications

<details>
<summary>Show the specifications</summary>

| Feature | Arqam |
|---|---|
| Whole digits | No limit. Give the number as text or a BigInt. Words back to numbers reads up to 36 digits |
| Decimal places | No limit. An amount is rounded half up to its currency's places; `roundingMode: "trunc"` cuts instead |
| Input digits | Arabic-Western (0–9), Arabic-Eastern (٠–٩) and Persian (۰–۹). The decimal mark is `.` or `٫`. Leave out thousands separators: pass `"1250.5"` |
| Scales | Arabic (مليار), short (بليون) and long (European), with `scale` |
| Output numerals | Arabic-Western or Arabic-Eastern, with `arabicNumbers` |
| Currencies | 188 built in, plus your own with `registerCurrency` |
| Units of measure | 304 built in (`arqam/ar-units`) |
| Ordinals | 1 to 999,999, with gender and the three cases. Follows the Basran rule for iḍāfa |
| Approximate quantities | Seven forms with `approx`, each in the right gender and case: about (قرابة), over (ما يزيد على), under (أقل من), at least (ما لا يقل عن), at most (ما لا يزيد على), few (بضعة) and plus (نيّف) |
| Dates and times | Gregorian and Hijri (Umm al-Qura) dates, times, time zones, styles, durations and ranges |
| Grammar | Gender polarity of 3–10. The three cases. The dual, which loses its ن in iḍāfa. The four forms of the counted noun. Six tashkeel modes. Word order |
| Words back to numbers, `verify()` | Reads Fuṣḥā (الفصحى) and colloquial Arabic back into digits, whatever the hamza (`arqam/ar-fromWords`). `verify()` reports what differs |
| Grammar explainer | The إعراب of each word, with its rule (`arqam/ar-explain`). The [playground](https://arqampro.com/docs/playground.html) writes the call for you |
| Intl-style API | `NumberFormat`: `format`, `formatToParts`, `formatRange` |
| Languages | Arabic (built in) and English (`arqam/en`), each its own engine; more as modules |
| Documents | Cheque, invoice, receipt and contract wording, in Arabic, English or both (`toClause`) |
| Dependencies | None; no network calls |
| Data privacy | Everything runs on your device. Nothing you type is sent anywhere, in the library or on [arqampro.com](https://arqampro.com) |
| Runs in | Every current browser (modules or a plain `<script>`), Node 14.13+, Deno and bundlers |
| TypeScript | Full declarations (`dist/*.d.mts`) |
| Size | Engine 261.4 KB (79.4 KB gzipped). Each add-on is a separate file, loaded only if you use it |
| Licence | MIT |

</details>

## The calls

<details>
<summary>Show every call</summary>

| Call | Gives |
|---|---|
| `toWords(number, [locales], [options])` | the words, as `number.toLocaleString(locales, options)` would give figures. An array gives an array |
| `toParts(number, [options])` | the same words in parts: `prefix`, `sign`, `whole`, `fraction`, `suffix`, `brackets`, `figure`… |
| `toDate(date, [options])` | a date in words: Gregorian, Hijri or both. Styles `words`, `ordinal` and `compact`. Gulf, Levant or Maghreb month names |
| `toTime(time, [options])` | a time in words. Styles `common`, `exact` (صباحًا / مساءً), `h24` and `duration` (ساعتان ونصف). Can add the part of the day and the time zone |
| `toDateTime(moment, [options])` | a date with its time and time zone, in one phrase |
| `toFraction(fraction, [options])` | a fraction in words: 3/4 → ثلاثة أرباع، 3 1/2 → ثلاثة ونصف |
| `NumberFormat([locales], [options])` | Intl's formatter, in words: `format()`, `formatToParts()`, `formatRange()` and `resolvedOptions()`. It rounds as Intl does |
| `config(options)` | standing options for the calls that follow |
| `createArqam([options])` | an instance with its own options, for example one per user on a server |
| `removeTashkeel(text, [options])` | any Arabic text without its tashkeel (113 marks) |
| `nisba(name, [{feminine}])` | the نسبة adjective of a place name: قطر → قطري، كوريا الشمالية → كوري شمالي |
| `registerCurrency(code, attributes)` | add or change a currency (or a counted noun) for the session |
| `registerTimeZone(zone, name)` | give an Arabic name to a time zone that is not on the built-in list |
| `utils` | the building blocks, such as `count` (any counted noun), `ordinal`, `parseDate`, `hijri`, `toCase` and `options` (every option) |
| `reset()`, `options()`, `version`, `currencies`, `regions`, `timeZones`, `defaults`, `optionNames` | state and tables |
| `toBilingual(number, code, [options])` | the amount in Arabic and English, with the figure: `{ar, en, figure}` (with `arqam/en`) |
| `toLanguages(number, code, languages, [options])` | the same for any languages loaded: `{ar, en, …, figure}` |
| `toClause(kind, number, code, [options])` | the wording for a cheque, invoice, receipt or contract, in Arabic, English or both |
| `NumberFormat.supportedLocalesOf(locales)` | the locales of a language that is loaded (English with `arqam/en`) |

```js
arqam.utils.count(11, {single: "سيارة", plural: "سيارات", gender: "feminine"});
// إحدى عشرة سيارةً

arqam.utils.toCase("السادس والعشرون", "jarr");   // السادس والعشرين

arqam.removeTashkeel("أَلْفٌ وَمِائَتَانِ");   // ألف ومائتان

arqam.nisba("قطر");   // قطري
```

```js
import {toWords, toParts, createArqam} from "arqam";

toWords("11", {ordinal: "f"});   // الحادية عشرة

toWords("21", {ordinal: "m", ordinalDefinite: "off"});   // حاد وعشرون  (without الـ)

toWords("1250", {currency: "EGP", wordOrder: "small"});
// خمسون ومائتان وألف جنيه مصري  (the classical order)

toParts("-1250.5", {currency: "EGP"}).whole;   // ألف ومائتين وخمسين جنيهًا مصريًا  (after سالب)

const kw = createArqam({currency: "KWD"});
kw.toWords("2.5");   // ديناران كويتيان، وخمسمائة فلس
```

`toWords(number, [locales], [options])` is the same as `arqam(…)` and `arqam.toWords(…)`. A currency code in place of
the locale makes the number an amount: `toWords(number, "QAR", [options])`.

</details>

## Options

<details>
<summary>Show every option</summary>

More than sixty (60) options, all explained with their real output in the [manual](https://arqampro.com/docs/arqamAR-manual.html). The ones
used most:

| Option | Values | What it does |
|---|---|---|
| `style` | decimal / currency / percent / unit / ordinal / fraction / time / date / dateTime | what the number is (Intl's styles, and Arqam's) |
| `currency` | an ISO code (`"QAR"`), a registered code, or `""` | the currency (Intl's name), or a plain number |
| `tashkeel` | alif (default) / none / fatha / tanween / endings / full | the vowel marks: the tanween alif by default (ريالًا), none for plain text, up to full |
| `ierab` | raf / nasb / jarr | the case ending (الرفع، النصب، الجر) |
| `legal` | none / auto / full | the form that cannot be misread on a cheque or contract |
| `ordinal` | masculine / feminine | الأول، الحادية والعشرون… |
| `prefix`, `suffix` | text | «فقط» … «لا غير» |
| `brackets`, `numSymbol` | start / end / decimal; code / english / native / sign / name | the figure in brackets, and how the currency shows in it |
| `decFormat` | auto / words / figures / digits / … / decimal / slash | how the decimals are written |
| `compact` | on / off | figures with the scale words, as the press writes: 5 ملايين |
| `arabicNumbers` | eastern / western (on / off) | Arabic-Eastern numbers (٠١٢٣) in the figures |
| `approx` | about / over / under / atLeast / atMost / few / plus | قرابة، ما يزيد على، أقل من، ما لا يقل عن، ما لا يزيد على، بضعة، نيّف |
| `locale` | `"ar"`, `"ar-QA"` … the 22 Arab League locales | the region's currency, month names, digits, separators and time zone |
| `timeZone`, `zoneName` | an IANA name; city / country / offset / both / off | the time zone of an exact moment, and how it is named |

Coded values take a readable name or a short code:

- `tashkeel`: none, alif, fatha, tanween, endings, full (or `""`, `a`, `h`, `t`, `p`, `f`)
- `ierab`: raf, nasb, jarr
- `legal`: none, auto, full
- `numSymbol`: code, english, native, sign, name, none
- `decFormat`: auto, words, figures, digits, words-words, words-figures, figures-words, figures-figures, decimal, slash
- `ordinal`: masculine, feminine

Older names still work, so existing code does not break: for `numSymbol`, `latin` means `english` and `symbol` means
`native`.

A misspelt option or a bad value throws a `TypeError` that says what is wrong ("did you mean tashkeel?").
With `strict: "on"`, a number or date that cannot be written throws too, instead of returning `""`.

</details>

## The Intl-style formatter

`arqam.NumberFormat`, as `Intl.NumberFormat` but in Arabic words. The locale is optional ("ar"); an object first is
the options; `new` is optional.

```js
import {NumberFormat} from "arqam";
import "arqam/ar-units";   // only for style "unit"; adds itself to arqam.NumberFormat

new NumberFormat("ar-QA", {style: "currency"}).format(1234.5);
// ألف ومائتان وأربعة وثلاثون ريالًا قطريًا، وخمسون درهمًا          (the currency of the locale's country)

NumberFormat({style: "percent", maximumFractionDigits: 1}).format(0.125);
// اثنا عشر فاصلة خمسة بالمائة

NumberFormat({style: "unit", unit: "kilometer"}).format(12.5);   // اثنا عشر كيلومترًا، وخمسمائة متر

NumberFormat({style: "ordinal", ordinal: "feminine"}).format(21);   // الحادية والعشرون

[1, 2, 3].map(NumberFormat({style: "ordinal"}).format);   // ["الأول", "الثاني", "الثالث"]

NumberFormat({style: "currency", currency: "QAR"}).formatRange(1000, 2000);
// من ألف ريال قطري إلى ألفي ريال قطري

NumberFormat({style: "date"}).formatRange("2026-11-01", "2026-11-15");
// من الأول إلى الخامس عشر من شهر نوفمبر لعام ألفين وستة وعشرين للميلاد
```

<p align="left"><img src="images/readme/example-ord.png" width="690" alt="Arqam: the ordinals first, second and third, in coloured words"></p>

<p align="left"><img src="images/readme/example-range.png" width="690" alt="Arqam: 1,000 to 2,000 Qatari riyals as a range, in coloured words"></p>

<p align="left"><img src="images/readme/example-daterange.png" width="690" alt="Arqam: the dates 1 to 15 November 2026 as a range, in coloured words"></p>

Styles: decimal, percent, currency, unit (as in Intl) and ordinal, fraction, time, date, dateTime (Arqam's own).

`formatToParts()` gives the words in labelled parts (integer, currency, minorCurrency …) for separate fields.

The Intl
option names (currency, currencyDisplay, numberingSystem, calendar, maximumFractionDigits, roundingMode, signDisplay)
and every Arqam option work together; Arqam's name wins if both are given.

## Units of measure

The units add-on (`arqam/ar-units`, or `src/arqamAR-units.js`) brings 304 units: lengths, areas, volumes, weights, speeds,
times, data, electrical units, pressure, energy, flow, fuel use and more. A unit is found by its Intl name
(`"kilometer-per-hour"`), its key (`"E04"`) or its Arabic name (`"كيلومتر في الساعة"`).

```js
arqam.NumberFormat({style: "unit", unit: "kilometer-per-hour"}).format(120);
// مائة وعشرون كيلومترًا في الساعة
```

<p align="left"><img src="images/readme/example-unit.png" width="690" alt="Arqam: 120 kilometres per hour, in coloured words"></p>

Each unit is written in the file with named fields (`majorSingle`, `majorPlural`, `majorGender`, `symbolNative` …); the
file's header and the [manual](https://arqampro.com/docs/arqamAR-developers.html#lib-nf-unitfields) list every field.

## Regions and time zones

`locale` reaches every call: the 22 Arab League locales give their currency, month names, digits, separators and time
zone.

An exact moment (ISO with `Z` or an offset, or a `Date`) is moved to the zone and named after its city; 35 world
airline hubs are named too, and `registerTimeZone()` names any other zone. The zone rules come from the browser or Node
(IANA); Arqam holds the names only.

```js
arqam.toDateTime("2026-11-24T06:15:00Z", {locale: "ar-SA"});
// الرابع والعشرون من شهر نوفمبر لعام ألفين وستة وعشرين للميلاد، الساعة التاسعة وخمس عشرة دقيقةً صباحًا بتوقيت مكة المكرمة

arqam.toTime("2026-11-24T06:15:00Z", {timeZone: "Europe/London"});
// الساعة السادسة وخمس عشرة دقيقةً صباحًا بتوقيت لندن
```

<p align="left"><img src="images/readme/example-datetime.png" width="690" alt="Arqam: 24 November 2026, 9:15 in the morning, Makkah time, in coloured words"></p>

## Approximate quantities

When the exact figure is not wanted, or not known, `approx` writes the number as an approximation, with the right
gender and case:

```js
arqam("2500", "LBP", {approx: "about"});   // قرابة ألفين وخمسمائة ليرة لبنانية

arqam("2500", "LBP", {approx: "over"});   // ما يزيد على ألفين وخمسمائة ليرة لبنانية

arqam("2500", "LBP", {approx: "under"});   // أقل من ألفين وخمسمائة ليرة لبنانية

arqam("2500", "LBP", {approx: "atLeast"});   // ما لا يقل عن ألفين وخمسمائة ليرة لبنانية

arqam("2500", "LBP", {approx: "atMost"});   // ما لا يزيد على ألفين وخمسمائة ليرة لبنانية

arqam("5000", "IQD", {approx: "few"});   // بضعة آلاف دينار عراقي

arqam("300", "DZD", {approx: "few"});   // بضع مئات من الدنانير الجزائرية

arqam("15", "SDG", {approx: "few"});   // بضعة عشر جنيهًا سودانيًا

arqam("125", "MAD", {approx: "plus"});   // مائة ونيّف وعشرون درهمًا مغربيًا
```

<p align="left"><img src="images/readme/example-approx6.png" width="690" alt="Arqam: six ways to write an approximate amount, in coloured words"></p>

<p align="left"><img src="images/readme/example-approx.png" width="690" alt="Arqam: about 125 Moroccan dirhams (نيّف), in coloured words"></p>

«بضع» (`few`) stands for 3 to 9 of something: give 5, 15, 25, 500 or 5000.

«نيّف» (`plus`) stands for 1 to 9 above ten, a round ten or a hundred: give 15, 25, 125 or 103. It goes before the tens
(«نيّف وعشرون»), or after them with `nayyifOrder: "after"` («عشرون ونيّف»), and always keeps its shadda. Most dictionaries
give «نيّف» as 1 to 9; some give 1 to 3, with 4 to 9 as «بضع».

A number that neither fits gives `""`; with `strict: "on"` it throws a `RangeError`.

## Fractions

A fraction is written as you type it: `3/4`, `3 1/2`, `3½`, `-3/4`. Halves to tenths are named (ثلث، ربع … عشر); above
tenths a fraction is «أجزاء من». A value of one or more is a mixed number unless `fractionMixed: "off"`.

In full tashkeel the first two letters take a damma (رُبُعٌ، خُمُسٌ). At every other level, خمس, سبع, تسع and عشر, and
the duals of ربع and ثمن, keep a damma on the first letter, so they cannot be read as numbers: خُمس (a fifth), not خمس
(five); رُبعان (two quarters), not ربعين (forty).

```js
arqam("3/4");   // ثلاثة أرباع

arqam("3½");   // ثلاثة ونصف

arqam("-3/4");   // سالب ثلاثة أرباع

arqam.toFraction("7/16");   // سبعة أجزاء من ستة عشر

arqam.toFraction("5/3", {fractionMixed: "off"});   // خمسة أثلاث

arqam.toFraction("3/4", {fractionForm: "math"});   // ثلاثة على أربعة
```

A fraction of a noun (`fractionOf`): the fraction takes the case you ask for and your words follow it exactly as you give
them. With a currency the exact amount is written in the small unit, or the fraction is named with `fractionUnit: "named"`:

```js
arqam.toFraction("2/3", {fractionOf: "المبلغ", ierab: "nasb"});   // ثلثي المبلغ

arqam.toFraction("2/3", {fractionOf: "الْمَبْلَغِ", ierab: "nasb", tashkeel: "full"});   // ثُلُثَيِ الْمَبْلَغِ

arqam.toFraction("3/4", {currency: "QAR"});   // خمسة وسبعون درهمًا قطريًا

arqam.toFraction("3/4", {currency: "QAR", fractionUnit: "named"});   // ثلاثة أرباع ريال قطري
```

The fraction words in every form, case and tashkeel level are in the [golden book](golden/README.md)'s fraction files.

## Words back to numbers

`arqam/ar-fromWords` reads Arabic number words in any text (dialects too), with fractions, currencies and a cheque check. It is
a sub-library: it uses the engine's own functions, and importing it brings the engine with it.

```js
import wordsToNumbers, {find, verify} from "arqam/ar-fromWords";

wordsToNumbers("لدي ألفان وخمسمائة ريال وخمستاشر كتاب");   // لدي 2500 ريال و15 كتاب

wordsToNumbers("دفعت ثلاثة أرباع المبلغ");   // دفعت 3/4 المبلغ

wordsToNumbers("سبعة أجزاء من ستة عشر", {fractions: "on"});   // 7/16

wordsToNumbers("ألف، ومائتان وخمسون ريالًا قطريًا، وخمسون درهمًا", {currency: "code"});
// 1250.50 QAR

verify("فقط ألف ومائتان وخمسون ريالًا قطريًا لا غير", "1250", {currency: "QAR"}).ok;   // true

verify("ألف ريال قطري، وخمسون درهما", "1250.75", {currency: "QAR"}).issue;   // both

verify("ألف ريال قطري، وخمسون درهما", "1250.75", {currency: "QAR"}).difference;   // -250.25

verify("ألف ريال قطري، وخمسون درهما", "1250.75", {currency: "QAR"}).expectedWords;

// ألف ومائتان وخمسون ريالًا قطريًا، وخمسة وسبعون درهمًا
```

<p align="left"><img src="images/readme/example-w2n.png" width="690" alt="Arqam: Arabic words read back as numbers, in coloured words"></p>

### English words back to numbers

`arqam/en-fromWords` reads English number words back to numbers: every form the English engine writes, in US or UK style
and any letter case, amounts in the 188 currencies and the crypto coins, and numbers inside a sentence. It adds
`fromWords`, `findNumbers` and `verify` to `arqamEN`, with the Arabic reader's results. It keeps no words of its own:
the engine gives it its number words and currency names, so a currency added with `registerCurrency()` is read too.

```js
import "arqam/en";
import arqamENFromWords from "arqam/en-fromWords";

arqamEN.fromWords("One thousand two hundred fifty Qatari riyals, and fifty dirhams");   // 1250.5

arqamEN.fromWords("twenty-first", {ordinals: "on"});   // 21

arqamEN.verify("One thousand two hundred fifty US dollars only", "1250", {currency: "USD"}).ok;   // true

arqamENFromWords("Pay five hundred Qatari riyals and fifty dirhams", {currency: "code"});   // Pay 500.50 QAR
```

When the words and the figure differ, `verify()` says how: `issue` is "whole" (the whole units differ), "subunit" (only
the fraction), "both", "currency", "none" (no amount in the words) or "several"; `difference` is what the words say
minus the figure; `expectedWords` is the figure in words. A mismatch is reported, never judged.

`unread()` lists what the reader could not read beside the numbers it read: a word one letter from a number word
(`"unknown"`, with the word it is `near`), or two numbers side by side that no reading order makes one (`"split"`):

```js
import {unread} from "arqam/ar-fromWords";

unread("دفعت ألف ومائتين وخمسن ريالا")[0].text;   // وخمسن
```

Once it is loaded, the engine has both directions: `arqam.fromWords(text)`, `arqam.findNumbers(text)` and
`arqam.verify(words, number)`.

## Explain the grammar

`arqam/ar-explain` (also a sub-library) gives every word with its إعراب, the reason and the rule, as the «اشرح» button on
the page.

```js
import {explain} from "arqam/ar-explain";

explain("13", {currency: "SYP"}).words[0].why;
// الجزء الأول من 13 يخالف المعدود: «ليرة» مؤنث فجاء بلا تاء.
```


<p align="left"><img src="images/readme/grammar.png" width="760" alt="arqam/ar-explain: each word of 23 Qatari riyals with its case and rule"></p>

## Arabic-Eastern and Arabic-Western numbers

<details>
<summary>Show how digits are read and written</summary>

The figures in brackets are Arabic-Western numbers (0123456789) by default; `arabicNumbers: "eastern"` (or `"on"`, or
`-u-nu-arab` in the locale) writes Arabic-Eastern numbers (٠١٢٣٤٥٦٧٨٩) with the Arabic separators. A region
(`locale`) gives Arabic-Eastern numbers in Egypt, Iraq, Jordan, Palestine, Saudi Arabia, Sudan, Syria and Yemen, and
Arabic-Western numbers everywhere else; `arabicNumbers` changes it either way:

```js
arqam.toWords("1250.5", "ar-SA", {style: "currency", brackets: "end"});
// ألف ومائتان وخمسون ريالًا سعوديًا، وخمسون هللةً (١٬٢٥٠٫٥٠ SAR)

arqam.toWords("1250.5", "ar-KW", {style: "currency", brackets: "end"});
// ألف ومائتان وخمسون دينارًا كويتيًا، وخمسمائة فلس (1,250.500 KWD)

arqam.toWords("1250.5", "ar-KW", {style: "currency", arabicNumbers: "eastern", brackets: "end"});
// ألف ومائتان وخمسون دينارًا كويتيًا، وخمسمائة فلس (١٬٢٥٠٫٥٠٠ KWD)
```

The Arabic separators:

- **Arabic decimal separator (`٫` / `U+066B`):** used in formal and typeset Arabic numbers, e.g. `٣٫١`
- **Arabic thousands separator (`٬` / `U+066C`):** groups large numbers into thousands, e.g. `١٬٠٠٠٬٠٠٠`

```js
arqam.toWords("1250.50", "USD", {brackets: "end", arabicNumbers: "on"});
// ألف ومائتان وخمسون دولارًا أمريكيًا، وخمسون سنتًا (١٬٢٥٠٫٥٠ USD)
```

<p align="left"><img src="images/readme/example-eastern.png" width="690" alt="Arqam: 1250.50 US dollars with the figure in Arabic numerals, in coloured words"></p>

</details>

## Languages

Each language is an engine of its own, loaded with its module, and reached through `arqam` by its locale. Each has
its own README and manual:

| Language | Module | Locales | README | Manual |
|---|---|---|---|---|
| Arabic | built in: the default | `ar`, `ar-QA`, `ar-SA` … (the region gives its currency, digits and month names) | [this README](#the-arabic-engine-arqamar) | [Arabic](https://arqampro.com/docs/arqamAR-manual.html) |
| English | `arqam/en` | `en-US` (no «and»), `en-GB`, `en-IN` (lakh and crore) … | [en/README.md](en/README.md) | [English](https://arqampro.com/docs/arqamEN-manual.html) |

What joins the languages is in the library only: amounts in two languages at once and the wording of documents.
The number of decimals of each currency comes from Arqam's one currency table, so every language agrees on it.
[The library's manual](https://arqampro.com/docs/manual.html) covers these.

```js
import arqam from "arqam";
import "arqam/en";   // English: adds itself to arqam, so it needs no name

arqam.NumberFormat.supportedLocalesOf(["ar-QA", "en-GB", "fr-FR"]);   // ["ar-QA","en-GB"]
```

## Two languages at once

Both languages at once, as on a bilingual cheque or contract:

```js
arqam.toBilingual("1250.50", "QAR").ar;
// فقط ألف ومائتان وخمسون ريالًا قطريًا، وخمسون درهمًا لا غير

arqam.toBilingual("1250.50", "QAR").en;
// One Thousand Two Hundred and Fifty Qatari Riyals, and Fifty Dirhams Only

arqam.toBilingual("1250.50", "QAR").figure;   // 1,250.50 QAR
```

<p align="left"><img src="images/readme/example-bi.png" width="690" alt="Arqam: 1250.50 Qatari riyals in Arabic and English, in coloured words"></p>

`toBilingual()` writes «فقط … لا غير» and "Only" (`only: "off"` leaves them out), the Arabic with the tanween on the
alif as on cheques (`tashkeel` changes it), and the English in UK style with "Only" at the end (`style: "us"` leaves out
the "and", `onlyEn: "start"` puts "Only" first).

`toLanguages(number, code, ["ar", "en"])` does the same for any languages that are loaded.

## Documents: cheques, invoices, receipts, contracts

`toClause(kind, number, code, [options])` writes the wording of a document around the amount: `"cheque"`, `"invoice"`,
`"receipt"` or `"contract"` (a contract article). It gives `{text, lines, words, figure}`; `lang: "en"` gives it in
English, `lang: ["ar", "en"]` in both. The wording is Arqam's own, the same as the «مستندات» mode of the
[Arqam page](https://arqampro.com); it does not claim to follow any bank's or regulator's form.

```js
arqam.toClause("cheque", "15400.75", "QAR", {payee: "شركة الخليج للتجارة"}).lines[1];
// مبلغًا وقدره: فقط خمسة عشر ألفًا وأربعمائة ريال قطري، وخمسة وسبعون درهمًا لا غير (15,400.75 QAR)

arqam.toClause("cheque", "15400.75", "QAR", {payee: "Gulf Trading Co.", lang: "en"}).lines[1];
// The sum of: Fifteen Thousand Four Hundred Qatari Riyals, and Seventy-Five Dirhams Only (QAR 15,400.75)
```

Options: `payee`, `for` (what the amount is for), `ref` (the cheque, invoice or receipt number), `date` (ISO text or a
`Date`), `hijri` (the Hijri date beside it), `clause` (the article number of a contract), `only` («فقط … لا غير», on by
default, off for a contract, where it would sit inside a sentence), `tashkeel` (the Arabic; the tanween on the alif by
default) and `lang`.


<p align="left"><img src="images/readme/cheque.png" width="720" alt="A cheque for 15,400.75 QAR with the amount in coloured Arabic words, written by Arqam"></p>

## Adding a language

A new language (French, German …) is a new engine and its documents; the library does not change:

1. the engine `arqamXX.js` (XX the ISO 639-1 code in capitals) with its `NumberFormat`, that puts itself in the
   library's table of languages (`globalThis[Symbol.for("arqam.languages")].xx`), so its locales reach it;
2. its README, `xx/README.md`, and its manual, `docs/arqamXX-manual.html`, and its line in the table above;
3. its document wording, if it writes documents, its tests, and its module `arqam/xx`.

**The names.** Each part is named `arqam` + the language's code + what it does; the engine, which writes numbers in
words, is the language's plain name:

| Part | Arabic | English | A new language |
|---|---|---|---|
| The engine (toWords) | `arqamAR.js` · `arqam` or `arqam/ar` | `arqamEN.js` · `arqam/en` | `arqamXX.js` · `arqam/xx` |
| Words back to numbers | `arqamAR-fromWords.js` · `arqam/ar-fromWords` | `arqamEN-fromWords.js` · `arqam/en-fromWords` | `arqamXX-fromWords.js` |
| The grammar of each word | `arqamAR-explain.js` · `arqam/ar-explain` | | |
| Units of measure | `arqamAR-units.js` · `arqam/ar-units` | | |

A part attaches its calls to its engine (`arqamEN.fromWords()`, `arqamAR.explain()`); as a plain script its own name has
no hyphen: `arqamARFromWords`, `arqamARExplain`, `arqamARUnits`, `arqamENFromWords`.

See [the library's manual](https://arqampro.com/docs/manual.html#s6).

## TypeScript, browsers, Node and size

- **TypeScript:** declarations for the Arabic and English engines, the reader, «اشرح» and the units (`dist/*.d.mts`); a
  misspelt option is a compile error.
- **Runs in** every current browser, Node 14.13+, Deno and bundlers. No network, no globals in the modules (the plain
  script defines `arqam` and its Arabic engine `arqamAR`, and nothing else), no dependencies.
- **Languages:** Arabic is built in; English is the module `arqam/en` ([`en/`](en/)); see [Languages](#languages) and [en/README.md](en/README.md).
- **Size (gzipped in brackets):** engine 261.4 KB (79.4 KB), words to numbers 107.2 KB (29.5 KB), «اشرح» 120.0 KB
  (30.9 KB), units 59.1 KB (9.8 KB), English 57.4 KB (18.8 KB). Load only what you use.

### TypeScript

The types check every option and its value, so a misspelt option is a compile error, not a silent mistake at run
time.

```ts
import arqam, { type ArqamOptions } from "arqam";

const cheque: ArqamOptions = {
  currency: "QAR",
  tashkeel: "alif",
  ierab   : "raf",
  prefix  : "فقط",
  suffix  : "لا غير",
  brackets: "end",
};

const words: string = arqam("15400.75", cheque);
// فقط خمسة عشر ألفًا وأربعمائة ريال قطري، وخمسة وسبعون درهمًا لا غير (15,400.75 QAR)

const wrong: ArqamOptions = { currency: "QAR", tashkeal: "full" };
// error TS2561: … 'tashkeal' does not exist in type 'ArqamOptions'. Did you mean to write 'tashkeel'?
```

Every option is typed with its values, so `ierab: "nominative"` is an error too (the values are `"raf"`, `"nasb"`,
`"jarr"` and their short codes).

## Documentation and online tools

| | |
|---|---|
| **[The Arqam page](https://arqampro.com)** | type a number and see its words, with every option; batch conversion; «اشرح» |
| **[The manuals](https://arqampro.com/docs/manual.html)** | the library; [Arabic](https://arqampro.com/docs/arqamAR-manual.html): every call, option and error with its real output, and more than 500 questions; [English](https://arqampro.com/docs/arqamEN-manual.html) |
| **[The playground](https://arqampro.com/docs/playground.html)** | run the library in your browser, with ready examples for every feature |
| **[Speed](https://arqampro.com/docs/benchmark.html)** | how fast it writes numbers of 10 to 1,000,000 digits; `node tools/benchmark.js` measures your machine |
| **[Download](https://arqampro.com/download/)** | the modules and TypeScript declarations, without npm |
| **[docs/DEVELOPER.md](docs/DEVELOPER.md)** | how the library is built and tested |

### The website: arqampro.com

[arqampro.com](https://arqampro.com) is the home of Arqam. Everything on it runs in your browser on this library, with
no sign-up and no network calls once the page is open.

- **The Arqam page**, in three modes:
  - «سريع» (Quick): one box for everything. Type a number, an amount (`1250 QAR`), a date, a time, a fraction, a unit
    or Arabic words, and the type is recognised.
  - «احترافي» (Professional): every option of the library, other forms of the same words, a check that reads the words
    back, and «اشرح», the grammar of every word.
  - «مستندات» (Documents): the amount placed in a cheque, an invoice, a contract clause or a receipt, ready to copy or
    print.
  - Also: batch conversion with Excel and CSV export, recent conversions, the 22 Arab regions, and dark mode.
- **The manuals**: the library, Arabic (every call, option and error with its real output, and more than 500 questions
  and answers) and English.
- **The playground** (below).
- **Download**: the modules and the TypeScript declarations, without npm.

### The playground: a live engine and a code editor

[The playground](https://arqampro.com/docs/playground.html) is the whole library running in your browser, the same
engine as the npm package, with a code editor beside it:

- **Builder:** choose a call (amounts, numbers, ordinals, dates, times, fractions, ranges, approximate quantities,
  time zones) and its options. The playground writes the code, shows it under «The code for this result», and runs it.
- **Code editor:** write your own code against `arqam`. It is coloured as you type, an Arabic string reads right to
  left, and Ctrl+Enter (or ▶ Run) runs it, with one result for each line. A loop that never ends is stopped rather than
  freezing the tab.
- **Result views:** the words, their parts (`formatToParts`), the JSON, the words read back into numbers, «اشرح» (the
  grammar of every word), and the same call in every case and tashkeel mode side by side.
- **Examples** for beginners and advanced users, one click each, plus Copy code, Copy words and a share link that
  opens the playground with your code.

## This repository

| Folder | What is in it |
|---|---|
| [`src/`](src/) | the library as plain scripts: `arqamAR.js`, `arqamAR-fromWords.js`, `arqamAR-explain.js`, `arqamAR-units.js` |
| [`dist/`](dist/) | the ES modules, TypeScript declarations and `SRI.txt` (what npm installs) |
| [`types/`](types/) | the TypeScript declarations (copied into `dist/` by the build) |
| [`ar/`](ar/) | the README of the Arabic engine `arqamAR` (its code is in `src/`) |
| [`en/`](en/) | the English engine `arqamEN`, and its README |
| [`extras/`](extras/) | standalone helpers (scale names, ordinals, tashkeel and hamza removal, نسبة) and earlier work |
| [`tests/`](tests/) | the library's tests: `npm test` |
| [`tools/`](tools/) | the build tools for `dist/` and the units add-on |
| [`js/`](js/) | the currency and unit tables the units add-on is built from (shared with the page) |
| [`docs/`](docs/) | `DEVELOPER.md` |

The Arqam page, manual and playground are published on [arqampro.com](https://arqampro.com).

## Licence and author

MIT licence (see [LICENSE](LICENSE)). © 2020–2026 Mohsen Alyafei (محسن اليافعي).

