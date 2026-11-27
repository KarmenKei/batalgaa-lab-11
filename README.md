# Лаб 11 · PIT mutation testing

**Овог нэр:** [Овог нэрээ оруулна]  
**Оюутны код:** [Оюутны кодоо оруулна]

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

![JaCoCo-ийн эхний тайлан](results/images/jacoco-start.png)

Тестүүд бүх мөрийг ажиллуулсан боловч анхны assertion-ууд олон буруу үр дүнг зөвшөөрч байв. Жишээ нь `letterGrade(95)` хоосон мөр буцаасан ч `assertNotNull` амжилттай өнгөрнө. Иймээс мөрийн хамралт 100% байсан ч эхний тестийн багц 46 мутантыг илрүүлээгүй.

Эхний хэмжилтийн файлууд [Maven verify](results/mvn-verify-start.txt), [JaCoCo CSV](results/jacoco-start.csv), [PIT](results/pit-start.txt).
