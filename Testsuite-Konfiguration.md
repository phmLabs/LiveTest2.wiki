## Beispielkonfiguration
<pre>TestCases:

 TextPresent_body:
  TestCase: LiveTest\TestCase\General\Html\TextPresent
  Parameter:
   text: "Headline"
  UseSessions:
   - sessionname1

Sessions:

 sessionname1:
  AllowCookies: true
  Pages:
   - http://www.google.com
   - /livetest.html
</pre>

## Testfälle

## Sessions

## Session-Gruppen