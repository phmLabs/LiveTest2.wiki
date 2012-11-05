Dieser Testfall nimmt eine HTML-Seite als Basis und prüft, ob alle dort eingebundenen Files auch erreichbar sind. 

## Beispiel
<pre>
  includesComplete:
    TestCase: LiveTest\TestCase\General\Html\IncludesAvailable
    Parameter:
      timeoutInSeconds: 10
      urlsToIgnore:
       - /favicon.ico
      urlsToIgnoreRegEx:
       - '#^http[s]{0,1}://www.phmlabs.com.*#is'
</pre>

## Parameter
* **timeoutInSeconds** Nach der angegebenen Zeit in Sekunden bricht der Versuch die Seite zu erreichen ab und ein Fehler wird angezeigt.
* **urlsToIgnore** Urls, die explizit nicht getestet werden sollen, auch wenn sie auf der HTML-Seite vorkommen.
* **urlsToIgnoreRegEx** Urls, die diesen regulären Ausdrücken entsprechen werden nicht mit in die Überprüfung aufgenommen.