<pre>DefaultDomain: http://www.phmlabs.de/

MemoryLimit: 512M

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