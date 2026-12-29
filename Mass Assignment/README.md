# Mass Assignment

> mass assignment 공격은 웹 애플리케이션이 사용자가 입력한 값을 프로그램 객체의 속성이나 변수에 자동으로 할당할 때 발생할 수 있는 보안 취약점입니다. 사용자 권한이나 관리자 여부를 나타내는 플래그처럼 사용자가 접근할 수 없어야 하는 속성까지 변경할 수 있다면 문제가 됩니다.

## Summary

* [Methodology](#methodology)
* [Labs](#labs)
* [References](#references)

## Methodology

Mass assignment 취약점은 Object-Relational Mapping (ORM) 기법이나 함수를 사용해 사용자 입력을 객체 속성에 연결하는 웹 애플리케이션에서 가장 흔히 발생합니다. 이런 방식에서는 속성을 하나씩 갱신할 필요 없이 여러 속성을 한꺼번에 갱신할 수 있습니다. Ruby on Rails, Django, Laravel (PHP) 등 널리 쓰이는 웹 개발 프레임워크에서 이 기능을 제공합니다.

예를 들어 ORM을 사용하는 웹 애플리케이션의 사용자 객체에 `username`, `email`, `password`, `isAdmin` 속성이 있다고 가정해 보겠습니다. 일반적으로 사용자는 입력 양식에서 자신의 사용자 이름, 이메일, 비밀번호를 변경할 수 있고, 서버는 이 값을 사용자 객체에 할당합니다.

However, an attacker may attempt to add an `isAdmin` parameter to the incoming data like so:

```json
{
    "username": "attacker",
    "email": "attacker@email.com",
    "password": "unsafe_password",
    "isAdmin": true
}
```

If the web application is not checking which parameters are allowed to be updated in this way, it might set the `isAdmin` attribute based on the user-supplied input, giving the attacker admin privileges

## Labs

* [PentesterAcademy - Mass Assignment I](https://attackdefense.pentesteracademy.com/challengedetailsnoauth?cid=1964)
* [PentesterAcademy - Mass Assignment II](https://attackdefense.pentesteracademy.com/challengedetailsnoauth?cid=1922)
* [Root Me - API - Mass Assignment](https://www.root-me.org/en/Challenges/Web-Server/API-Mass-Assignment)

## References

* [Mass Assignment Cheat Sheet - OWASP - March 15, 2021](https://web.archive.org/web/20260216020815/https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
* [What is Mass Assignment? Attacks and Security Tips - Yoan MONTOYA - June 15, 2023](https://www.vaadata.com/blog/what-is-mass-assignment-attacks-and-security-tips/)
