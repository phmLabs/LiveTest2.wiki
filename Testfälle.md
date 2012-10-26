LiveTest bringt von Haus aus eine Vielzahl von Testfällen mit. Diese behandeln hauptsächlich die Domänen HTML und HTTP. Falls Sie eine besondere Idee für einen neuen Testfall haben, tragen sie sie doch bitte in unseren Issue-Tracker ein, damit wir ihn gegebenenfalls in unser Repertoire übernehmen können.

Alternativ können Sie natürlich auch LiveTest von github forken, eigene Testfälle oder Reports erstellen und dann über einen Pull-Request Ihre Ideen nach einem Review zu LiveTest hinzufügen.

# Existierende Testfälle

## Html

* **IdPresent** Überprüft, ob eine bestimmte CSS-Id vorhanden ist.
* **IncludesAvailable** Überprüft, ob alle inkludierten Dateien auch vorhanden sind. Dies können sowohl CSS-, Bild-, als auch JavaScript-Dateien sein.
* **RegExNotPresent** Überprüft, ob ein regulärer Ausdruck nicht in einem HTML-Dokument vorkommt.
* **RegExOccurence** Vergleicht die Anzahl des Vorkommens eines regulären Ausdrucks mit einem definierten Wert.
* **RegExPresent** Überprüft, ob ein regulärer Ausdruck in einem HTML-Dokument vorkommt.
* **Size** Überprüft, ob sich die Größe der Seite in einem definierten Rahmen befindet.
* TextNotPresent
* TextPresent
* ValidMarkup
* XPath

### Html | Dom | XPath

* Exists
* Size

## Http

* ExpectedStatusCode
* LoadTime
* SuccessfulStatusCode

### Http | Header

* Exists
* FieldValueEquals

### Http | Header | Cache

* CacheControlDirectivesExists

## Json

* Valid

## Xml

* Valid
* WellFormed

### Xml | Rss

* Valid

### Xml | Sitemap

* Valid
* ValidIndex