LiveTest bringt von Haus aus eine Vielzahl von Testfällen mit. Diese behandeln hauptsächlich die Domänen HTML und HTTP. Falls Sie eine besondere Idee für einen neuen Testfall haben, tragen sie sie doch bitte in unseren Issue-Tracker ein, damit wir ihn gegebenenfalls in unser Repertoire übernehmen können.

Alternativ können Sie natürlich auch LiveTest von github forken, eigene Testfälle oder Reports erstellen und dann über einen Pull-Request Ihre Ideen nach einem Review zu LiveTest hinzufügen.

# Existierende Testfälle

## Html

* IdPresent
* IncludesAvailable
* RegExNotPresent
* RegExOccurence
* RegExPresent
* Size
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