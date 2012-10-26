<pre>DefaultDomain: http://www.bym.de/

MemoryLimit: 512M

Http:
  timeout: 5

Listener:

  ReportHtmlFile:
    class: LiveTest\Packages\Reporting\Listeners\Report
    parameter:
      format:
        class: LiveTest\Packages\Reporting\Format\Html
        parameter:
          template: html2.php
      writer:
        class: LiveTest\Packages\Reporting\Writer\File
        parameter:
          filename: ../test-reports/livetest.html

  Report_JUnit_File:
   class: LiveTest\Packages\Reporting\Listeners\Report
   parameter:
    format:
     class: LiveTest\Packages\Reporting\Format\JUnit
    writer:
     class: LiveTest\Packages\Reporting\Writer\File
     parameter:
      filename: ../test-reports/livetest.xml</pre>