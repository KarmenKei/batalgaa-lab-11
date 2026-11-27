# Лаб 11 · PIT mutation testing

**Овог нэр:** Ц.Бэлгүтэй  
**Оюутны код:** B232270053

## Ажиллуулсан орчин

```text
$ java -version
openjdk version "23.0.2" 2025-01-21
OpenJDK Runtime Environment Homebrew (build 23.0.2)
OpenJDK 64-Bit Server VM Homebrew (build 23.0.2, mixed mode, sharing)
$ mvn -version
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /opt/homebrew/Cellar/maven/3.9.9/libexec
Java version: 23.0.2, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/23.0.2/libexec/openjdk.jdk/Contents/Home
Default locale: en_US, platform encoding: UTF-8
OS name: "mac os x", version: "14.5", arch: "aarch64", family: "mac"
```

## Эхний хэмжилт

JaCoCo Line Coverage **25/25 (100%)**, Branch Coverage **38/41**. PIT Mutation Coverage **17/63 (27%)**.

![JaCoCo-ийн эхний тайлан](results/images/jacoco-start.jpg)

Тестүүд бүх мөрийг ажиллуулсан боловч анхны assertion-ууд олон буруу үр дүнг зөвшөөрч байв. Жишээ нь `letterGrade(95)` хоосон мөр буцаасан ч `assertNotNull` амжилттай өнгөрнө. Иймээс мөрийн хамралт 100% байсан ч эхний тестийн багц 46 мутантыг илрүүлээгүй.

Эхний хэмжилтийн файлууд [Maven verify](results/mvn-verify-start.txt), [JaCoCo CSV](results/jacoco-start.csv), [PIT](results/pit-start.txt).

## A · Эхний хэмжилтэд амьд үлдсэн мутантууд

Эхний PIT тайлангийн `SURVIVED` төлөвтэй 46 мутантыг доор бүртгэв. Нэг мөрөн дэх ижил тайлбартай мутантуудыг PIT-ийн bytecode индексээр ялгав. Үндэслэл баганад эх код болон мутантын үр дүн зөрөх бодит оролтыг өгсөн.

| Метод, мөр (индекс) | PIT-ийн мутацийн тайлбар | Ангилал | Үндэслэл ба арга хэмжээ |
| --- | --- | --- | --- |
| `letterGrade`, 20 (6) | changed conditional boundary | Тест дутуу | 0 дээр `"F"` буцаахын оронд exception шиднэ. B2 → 0. |
| `letterGrade`, 20 (10) | changed conditional boundary | Тест дутуу | 100 дээр `"A"` буцаахын оронд exception шиднэ. B2 → 100. |
| `letterGrade`, 23 (26) | changed conditional boundary | Тест дутуу | 90 дээр `"A"`-аас `"B"` болж өөрчлөгдөнө. B2 → 90. |
| `letterGrade`, 24 (35) | changed conditional boundary | Тест дутуу | 80 дээр `"B"`-ээс `"C"` болж өөрчлөгдөнө. B2 → 80. |
| `letterGrade`, 25 (44) | changed conditional boundary | Тест дутуу | 70 дээр `"C"`-ээс `"D"` болж өөрчлөгдөнө. B2 → 70. |
| `letterGrade`, 26 (53) | changed conditional boundary | Тест дутуу | 60 дээр `"D"`-ээс `"F"` болж өөрчлөгдөнө. B2 → 60. |
| `letterGrade`, 23 (26) | removed conditional - replaced comparison check with false | Тест дутуу | A салааг алгасвал 95 дээр `"B"` буцна. B1 → 95-д `"A"` шаардана. |
| `letterGrade`, 24 (35) | removed conditional - replaced comparison check with false | Тест дутуу | B салааг алгасвал 85 дээр `"C"` буцна. B1 → 85-д `"B"` шаардана. |
| `letterGrade`, 25 (44) | removed conditional - replaced comparison check with false | Тест дутуу | C салааг алгасвал 75 дээр `"D"` буцна. B1 → 75-д `"C"` шаардана. |
| `letterGrade`, 26 (53) | removed conditional - replaced comparison check with false | Тест дутуу | D салааг алгасвал 65 дээр `"F"` буцна. B1 → 65-д `"D"` шаардана. |
| `letterGrade`, 23 (26) | removed conditional - replaced comparison check with true | Тест дутуу | A салааг албадвал 85 дээр `"A"` буцна. B1 → 85-д `"B"` шаардана. |
| `letterGrade`, 24 (35) | removed conditional - replaced comparison check with true | Тест дутуу | B салааг албадвал 75 дээр `"B"` буцна. B1 → 75-д `"C"` шаардана. |
| `letterGrade`, 25 (44) | removed conditional - replaced comparison check with true | Тест дутуу | C салааг албадвал 65 дээр `"C"` буцна. B1 → 65-д `"D"` шаардана. |
| `letterGrade`, 26 (53) | removed conditional - replaced comparison check with true | Тест дутуу | D салааг албадвал 30 дээр `"D"` буцна. B1 → 30-д `"F"` шаардана. |
| `letterGrade`, 23 (28), 24 (37), 25 (46), 26 (55), 27 (60) | replaced return value with `""` | Тест дутуу | 95, 85, 75, 65, 30 дээр тус тус харгалзах үсгийн оронд хоосон мөр буцна. B1 → таван үсгийг яг шалгана. |
| `gpa`, 36 (88) | Changed switch default to be first case | Тест дутуу | F-г default-оос A салаа руу шилжүүлбэл `gpa([40])` нь 0.0-оос 4.0 болно. B1 → 0.0 шаардана. |
| `gpa`, 38 (102) | Replaced double addition with subtraction | Тест дутуу | B-ийн 3 оноог хасвал `gpa([95,85])` нь 3.5-аас 0.5 болно. B1 → 3.5 шаардана. |
| `gpa`, 40 (118) | Replaced double addition with subtraction | Тест дутуу | D-ийн 1 оноог хасвал `gpa([75,65])` нь 1.5-аас 0.5 болно. B1 → 1.5 шаардана. |
| `gpa`, 44 (134) | replaced double return with 0.0d | Тест дутуу | `gpa([95,85])` нь 3.5-ын оронд 0.0 буцаана. B1 → 3.5 шаардана. |
| `scholarship`, 48 (6) | changed conditional boundary | Тест дутуу | GPA 0 дээр 0% буцаахын оронд exception шиднэ. B2 → `(0, 0, false)`. |
| `scholarship`, 48 (12) | changed conditional boundary | Тест дутуу | GPA 4 дээр зөв оролтыг exception-оор буцаана. B2 → `(4.0, 15, false)`. |
| `scholarship`, 48 (6) | removed conditional - replaced comparison check with true | Тест дутуу | GPA-ийн доод хязгаарыг үл хэрэгсвэл сөрөг GPA дээр exception шидэхгүй. B2 → `(-0.01, 12, false)`. |
| `scholarship`, 51 (25) | removed conditional - replaced equality check with false | Тест дутуу | Зөрчилгүй `(3.9, 16, false)`-г 0% болгож орхино. B1 → 100% шаардана. |
| `scholarship`, 51 (25) | removed conditional - replaced equality check with true | Тест дутуу | Зөрчилтэй `(4.0, 20, true)`-д 100% олгоно. B1 → 0% шаардана. |
| `scholarship`, 52 (34) | changed conditional boundary | Тест дутуу | `(3.8, 15, false)` дээр GPA-ийн яг зааг хасагдаж 70% болно. B2 → 100% шаардана. |
| `scholarship`, 52 (37) | changed conditional boundary | Тест дутуу | `(3.8, 15, false)` дээр кредитийн яг зааг хасагдаж 70% болно. B2 → 100% шаардана. |
| `scholarship`, 53 (46) | changed conditional boundary | Тест дутуу | `(3.4, 12, false)` дээр GPA-ийн яг зааг хасагдаж 50% болно. B2 → 70% шаардана. |
| `scholarship`, 53 (49) | changed conditional boundary | Тест дутуу | `(3.4, 12, false)` дээр кредитийн яг зааг хасагдаж 50% болно. B2 → 70% шаардана. |
| `scholarship`, 54 (58) | changed conditional boundary | Тест дутуу | `(3.0, 0, false)` дээр 50%-ийн яг зааг хасагдана. B2 → 50% шаардана. |
| `scholarship`, 52 (34) | removed conditional - replaced comparison check with false | Тест дутуу | GPA шалгалтаар 100%-ийн салааг үргэлж алгасвал `(3.9, 16, false)` дээр 70% олгоно. B1 → 100% шаардана. |
| `scholarship`, 52 (37) | removed conditional - replaced comparison check with false | Тест дутуу | Кредит шалгалтаар 100%-ийн салааг үргэлж алгасвал `(3.9, 16, false)` дээр 70% олгоно. B1 → 100% шаардана. |
| `scholarship`, 53 (46) | removed conditional - replaced comparison check with false | Тест дутуу | GPA шалгалтаар 70%-ийн салааг үргэлж алгасвал `(3.5, 13, false)` дээр 50% олгоно. B1 → 70% шаардана. |
| `scholarship`, 53 (49) | removed conditional - replaced comparison check with false | Тест дутуу | Кредит шалгалтаар 70%-ийн салааг үргэлж алгасвал `(3.5, 13, false)` дээр 50% олгоно. B1 → 70% шаардана. |
| `scholarship`, 54 (58) | removed conditional - replaced comparison check with false | Тест дутуу | 50%-ийн салааг үргэлж алгасвал `(3.1, 5, false)` дээр 0% олгоно. B1 → 50% шаардана. |
| `scholarship`, 52 (34) | removed conditional - replaced comparison check with true | Тест дутуу | GPA босгыг арилгавал `(3.79, 15, false)` дээр 100% олгоно. B2 → 70% шаардана. |
| `scholarship`, 52 (37) | removed conditional - replaced comparison check with true | Тест дутуу | Кредит босгыг арилгавал `(3.8, 14, false)` дээр 100% олгоно. B2 → 70% шаардана. |
| `scholarship`, 53 (46) | removed conditional - replaced comparison check with true | Тест дутуу | GPA босгыг арилгавал `(3.39, 12, false)` дээр 70% олгоно. B2 → 50% шаардана. |
| `scholarship`, 53 (49) | removed conditional - replaced comparison check with true | Тест дутуу | Кредит босгыг арилгавал `(3.4, 11, false)` дээр 70% олгоно. B2 → 50% шаардана. |
| `scholarship`, 54 (58) | removed conditional - replaced comparison check with true | Тест дутуу | GPA босгыг арилгавал `(2.0, 1, false)` дээр 50% олгоно. B1 → 0% шаардана. |
| `scholarship`, 52 (39), 53 (51), 54 (60) | replaced int return with 0 | Тест дутуу | `(3.9, 16, false)`, `(3.5, 13, false)`, `(3.1, 5, false)` дээр тус бүр 100, 70, 50-ын оронд 0 буцна. B1 → хувийг яг шалгана. |

## B · Assertion ба зааг утгын тестүүд

| Үе шат | Үүссэн | Илрүүлсэн | Mutation Coverage | Бүтэн PIT гаралт |
| --- | ---: | ---: | ---: | --- |
| Эхлэл | 63 | 17 | 27% | [pit-start.txt](results/pit-start.txt) |
| B1 · Яг утгын assertion | 63 | 45 | 71% | [pit-B1.txt](results/pit-B1.txt) |
| B2 · Зааг утга | 63 | 63 | 100% | [pit-B2.txt](results/pit-B2.txt) |

B1-д starter-ийн ижил оролтуудыг ашиглаж, үсгэн дүн, GPA, тэтгэлгийн хувийг `assertEquals`-ээр шалгав. Ингэснээр нэмэлт 28 мутант илэрлээ.

B2-д үсгэн дүнгийн 90/89.99, 80/79.99, 70/69.99, 60/59.99 болон 0, 100 утгуудыг шалгав. GPA-д A, B, C, D, F тус бүрийн оноог тусад нь шалгав. Тэтгэлэгт 3.8 GPA ба 15 кредит, 3.4 GPA ба 12 кредитийн зааг тус бүрийг яг болон нэг нөхцөл нь дутуу үед туршсан. Мөн 3.0-ийн хоёр тал, GPA 0 ба 4, кредит 0, сөрөг GPA-г хамруулсан. Нэмэлт 18 мутант илэрч, эцсийн Mutation Coverage болон Test Strength хоёулаа 100% болов.

![Эцсийн PIT тайлан](results/images/pit-final.jpg)

## C · Гар мутаци ба equivalent мутант

`scholarship()`-д `gpa >= 3.8`-ийг түр `gpa > 3.8` болгож, PIT ажиллуулахгүйгээр `mvn test` ажиллуулав. 15 тестээс зөвхөн `scholarship_awardsFullAtExactGpaAndCreditThresholds` унав.

```text
ScholarshipCalculatorTest.scholarship_awardsFullAtExactGpaAndCreditThresholds:95 expected: <100> but was: <70>
```

GPA яг 3.8, кредит яг 15 үед өөрчилсөн нөхцөл 100%-ийн салааг алгасаж 70% буцаасан. [Гар мутацийн бүтэн гаралт](results/mvn-test-manual-mutant.txt). Туршилтын дараа `git restore -- src/main` ажиллуулж, 15 тест бүгд амжилттай болсныг шалгав.

**Equivalent жишээ.** `credits < 0`-ийг `credits <= -1` болгож өөрчилбөл `credits` нь `int` учраас хоёр нөхцөл бүх боломжит оролтод ижил утгатай. Иймээс exception шидэх болон хувь буцаах зан төлөв хэвээр байх тул ямар ч оролтын тест энэ өөрчлөлтийг илрүүлэхгүй.

## Дүгнэлт

Мөрийн хамралт тест ажиллахдаа эх кодын аль мөрүүдэд хүрснийг хэмждэг. Салааны хамралт шийдвэрийн ямар гаралтуудыг туршсаныг харуулдаг. Mutation coverage нь эх кодод зориуд оруулсан өөрчлөлтөөс хэдийг тест илрүүлснийг хэмждэг. Энэ төсөлд эхний тест бүх мөрд хүрсэн ч 63 мутантаас 17-г илрүүлсэн. Ижил оролт дээр хүлээгдэх утгыг яг шалгахад 28 мутант нэмж илэрсэн. Зааг болон дутуу нөхцөлүүдийг тусад нь шалгахад үлдсэн 18 мутант илэрсэн. AI-гаар үүсгэсэн тестүүд ч сул assertion бичих эсвэл зааг орхих боломжтой тул PIT-ээр ажиллуулж, амьд мутант бүрийг шаардлагатай тулгаж үзэх хэрэгтэй.

## Дахин ажиллуулах

Репозиторийг шинэ хавтсанд clone хийгээд төслийн үндсэн хавтсаас ажиллуулна.

```sh
mvn clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

JaCoCo тайлан `target/site/jacoco/index.html`, PIT тайлан `target/pit-reports/index.html` дээр гарна. PIT-ийн төгсгөлийн мөр `Generated 63 mutations Killed 63 (100%)` байх ёстой. А хэсгийн шинжилгээнд PIT-ийн HTML тайлангийн хамт XML гаргахын тулд `-DoutputFormats=HTML,XML` ашигласан.
