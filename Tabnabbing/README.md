# Tabnabbing

> Reverse tabnabbing은 원래 페이지에서 링크를 따라 열린 페이지가 원래 페이지의 내용을 바꿀 수 있는 공격입니다. 예를 들어 원래 페이지가 phishing 사이트로 바뀔 수 있습니다. 사용자는 처음에 정상적인 페이지에 접속했기 때문에 변경 사실을 알아차리기 어렵습니다. 특히 두 사이트의 모습이 비슷하면 더욱 그렇습니다. 바뀐 페이지에서 인증을 진행하면 인증 정보나 그 밖의 민감 정보가 정상 사이트 대신 phishing 사이트로 전송됩니다.

## Summary

* [Tools](#tools)
* [Methodology](#methodology)
* [Exploit](#exploit)
* [Discover](#discover)
* [References](#references)

## Tools

* [PortSwigger/discovering-reversetabnabbing](https://portswigger.net/bappstore/80eb8fd46bf847b4b17861482c2f2a30) - Discovering Reverse Tabnabbing

## Methodology

When tabnabbing, the attacker searches for links that are inserted into the website and are under his control. Such links may be contained in a forum post, for example. Once he has found this kind of functionality, it checks that the link's `rel` attribute does not contain the value `noopener` and the target attribute contains the value `_blank`. If this is the case, the website is vulnerable to tabnabbing.

## Exploit

1. Attacker posts a link to a website under his control that contains the following JS code: `window.opener.location = "http://evil.com"`
2. He tricks the victim into visiting the link, which is opened in the browser in a new tab.
3. At the same time the JS code is executed and the background tab is redirected to the website evil.com, which is most likely a phishing website.
4. If the victim opens the background tab again and doesn't look at the address bar, it may happen that he thinks he is logged out, because a login page appears, for example.
5. The victim tries to log on again and the attacker receives the credentials

## Discover

Search for the following link formats:

```html
<a href="..." target="_blank" rel=""> 
<a href="..." target="_blank">
```

## References

* [Reverse Tabnabbing - OWASP - October 20, 2020](https://web.archive.org/web/20200428035205/https://owasp.org/www-community/attacks/Reverse_Tabnabbing)
* [Tabnabbing - Wikipedia - May 25, 2010](https://web.archive.org/web/20251216150740/https://en.wikipedia.org/wiki/Tabnabbing)
