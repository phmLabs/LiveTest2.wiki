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

  Report_JUnit_File:
   class: LiveTest\Packages\Reporting\Listeners\Report
   parameter:
    format:
     class: LiveTest\Packages\Reporting\Format\JUnit
    writer:
     class: LiveTest\Packages\Reporting\Writer\File
     parameter:
      filename: /tmp/livetest.xml</pre>