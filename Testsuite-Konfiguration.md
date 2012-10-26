Die Testsuite-Konfiguration beinhaltet alle Informationen zu den zu überprüfenden Seiten und den dazugehörigen Testfällen mit ihrer Konfiguration. 

## Beispielkonfiguration

Die folgende Beispielkonfiguration würde auf den drei Seiten, die unter der Session "mySession" aufgeführt sind, mit dem Testfall "TextPresent_body" prüfen. Dabei wird auf der HTML-Code der Webseite genommen und nach dem Text "Headline" gesucht. Ist dieser vorhanden, so war der Test erfolgreich.

<pre>TestCases:
 TextPresent_body:
  TestCase: LiveTest\TestCase\General\Html\TextPresent
  Parameter:
   text: "Headline"
  UseSessions:
   - mySession

Sessions:
 mySession:
  Pages:
   - http://www.google.com
   - /livetest.html
</pre>

## Testfälle

Testfälle werden immer nach dem gleichen Schema konfiguriert. Zuerst wird ein **eindeutiger** Name gewählt, der zur Identifikation dient, um diesen Testfall in den Log-Files wieder zu erkennen. Im folgenden Beispiel wäre dies "TextPresent_body".

<pre>TestCases:
 TextPresent_body:
  TestCase: LiveTest\TestCase\General\Html\TextPresent
  Parameter:
   text: "Headline"
  UseSessions:
   - mySession</pre>



## Sessions

## Session-Gruppen