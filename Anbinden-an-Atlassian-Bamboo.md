Bei der Entwicklung von LiveTest2 standen effiziente Schnittstellen und die Produktivität der Anwender im Mittelpunkt. Eine Anbindung an den Continuous Integration Server [Atlassian Bamboo](http://www.atlassian.com/software/bamboo/overview) ist daher sehr einfach und schnell möglich.

# Einen Plan anlegen

# Einen Job anlegen

# Einen Task erstellen

Die Steuerung von LiveTest2 kann z.B. über das Werkzeug Ant erfolgen. Ant ist deckt das Spektrum von einfachen bis komplexen Anwendungsfällen.

Die Steuerung von LiveTest2 über einen Bamboo-Agent kann sehr einfach über ein ANT-Skript

<pre>
\<project\>
  \<target name="functional_tests"\>
    \<exec dir="${basedir}" executable="/app1/cmcwork/LiveTest2/bin/LiveTest"\>
      \<arg line="--config test/livetest/dev/functional/config.yml" /\>
      <arg line="--testsuite test/livetest/dev/functional/testsuite.yml" />
    </exec>
  </target>
</project>
</pre>
