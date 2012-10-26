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
   - { url: http://www.google.com } }
   - { url: /test/setCookie.php, post: {key: cookie_number_1, value: kekseeee } }
   - { url: /test/showRequest.php?test=test }</pre>

## Testfälle

## Sessions

## Session-Gruppen