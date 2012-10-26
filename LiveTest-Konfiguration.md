Prinzipiell werden alle Einstellung rund um das Tool in dieser Konfigurationsdatei getätigt. 

## Beispielkonfiguration

Diese Beispielkonfiguration würde die Testfälle gegen www.phmlabs.com ausführen und dabei die Ergebnisse in eine HTML-Datei unter `/tmp/livetest.html` schreiben.

<pre>DefaultDomain: http://www.phmlabs.de/

Listener:

  ReportHtmlFile:
    class: LiveTest\Packages\Reporting\Listeners\Report
    parameter:
      format:
        class: LiveTest\Packages\Reporting\Format\Html
      writer:
        class: LiveTest\Packages\Reporting\Writer\File
        parameter:
          filename: /tmp/livetest.html
</pre>