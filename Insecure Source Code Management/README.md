# Insecure Source Code Management

> Insecure Source Code Management (SCM)는 웹 애플리케이션과 서비스에 여러 심각한 취약점을 초래할 수 있습니다. 개발자는 보통 Git이나 Subversion (SVN) 같은 SCM 시스템으로 소스 코드의 버전을 관리합니다. 운영 환경에서 .git 및 .svn 폴더를 인터넷에 노출하는 등 보안 관리가 미흡하면 큰 위험이 따릅니다.

## Summary

* [Methodology](#methodology)
    * [Bazaar](./Bazaar.md)
    * [Git](./Git.md)
    * [Mercurial](./Mercurial.md)
    * [Subversion](./Subversion.md)
* [Labs](#labs)
* [References](#references)

## Methodology

웹 서버에서 버전 관리 시스템의 폴더가 노출되면 다음과 같은 심각한 보안 위험이 발생할 수 있습니다.

* **Source Code Leaks** : 소스 코드 저장소 전체가 유출되어 애플리케이션의 내부 로직이 드러날 수 있습니다.
* **Sensitive Information Exposure** : 코드베이스에 비밀 정보나 설정 파일, 인증 정보가 포함되어 있을 수 있습니다.
* **Commit History Exposure** : 과거 변경 이력을 통해 한때 노출되었다가 나중에 조치한 민감 정보가 다시 드러날 수 있습니다.

The first step is to gather information about the target application. This can be done using various web reconnaissance tools and techniques.

* **Manual Inspection** : Check URLs manually by navigating to common SCM paths.
    * Git: `http://target.com/.git/`
    * SVN: `http://target.com/.svn/`

* **Automated Tools** : Refer to the page related to the specific technology.

Once a potential SCM folder is identified, check the HTTP response codes and contents. You might need to bypass `.htaccess` or Reverse Proxy rules.

The NGINX rule below returns a `403 (Forbidden)` response instead of `404 (Not Found)` when hitting the `/.git` endpoint.

```ps1
location /.git {
  deny all;
}
```

For example in Git, the exploitation technique doesn't require to list the content of the `.git` folder (`http://target.com/.git/`), the data extraction can still be conducted when files can be read.

## Labs

* [Root Me - Insecure Code Management](https://www.root-me.org/fr/Challenges/Web-Serveur/Insecure-Code-Management)

## References

* [Hidden directories and files as a source of sensitive information about web application - bl4de - April 30, 2017](https://github.com/bl4de/research/tree/master/hidden_directories_leaks)
