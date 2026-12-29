# Insecure Management Interface

> Insecure Management Interface는 서버, 애플리케이션, 데이터베이스, 네트워크 장비 등을 관리하는 인터페이스의 취약점을 의미합니다. 이러한 인터페이스는 민감한 설정을 관리하며 시스템 구성을 변경할 수 있는 강력한 권한을 갖는 경우가 많아 주요 공격 대상이 됩니다.
> Insecure Management Interface에서는 강력한 인증, 암호화, IP 제한 등의 보안 조치가 미흡해 권한이 없는 사용자가 중요 시스템의 제어권을 얻을 수 있습니다. 기본 인증 정보 사용, 암호화되지 않은 통신, 관리 인터페이스의 인터넷 노출 등이 흔한 문제입니다.

## Summary

* [Methodology](#methodology)
* [References](#references)

## Methodology

Insecure Management Interface vulnerabilities arise when administrative interfaces of systems or applications are improperly secured, allowing unauthorized or malicious users to gain access, modify configurations, or exploit sensitive operations. These interfaces are often critical for maintaining, monitoring, and controlling systems and must be secured rigorously.

* Lack of Authentication or Weak Authentication:
    * Interfaces accessible without requiring credentials.
    * Use of default or weak credentials (e.g., admin/admin).

    ```ps1
    nuclei -t http/default-logins -u https://example.com
    ```

* Exposure to the Public Internet

    ```ps1
    nuclei -t http/exposed-panels -u https://example.com
    nuclei -t http/exposures -u https://example.com
    ```

* Sensitive data transmitted over plain HTTP or other unencrypted protocols

**Examples**:

* **Network Devices**: Routers, switches, or firewalls with default credentials or unpatched vulnerabilities.
* **Web Applications**: Admin panels without authentication or exposed via predictable URLs (e.g., /admin).
* **Cloud Services**: API endpoints without proper authentication or overly permissive roles.

## References

* [CAPEC-121: Exploit Non-Production Interfaces - CAPEC - July 30, 2020](https://web.archive.org/web/20260116113320/https://capec.mitre.org/data/definitions/121.html)
* [Exploiting Spring Boot Actuators - Michael Stepankin - February 25, 2019](https://web.archive.org/web/20250116045001/https://www.veracode.com/blog/research/exploiting-spring-boot-actuators)
* [Springboot - Official Documentation - May 9, 2024](https://web.archive.org/web/20140725032126/http://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html)
