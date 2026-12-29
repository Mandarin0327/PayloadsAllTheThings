# Insecure Management Interface

> Insecure Management Interface는 서버, 애플리케이션, 데이터베이스, 네트워크 장비 등을 관리하는 인터페이스의 취약점을 의미합니다. 이러한 인터페이스는 민감한 설정을 관리하며 시스템 구성을 변경할 수 있는 강력한 권한을 갖는 경우가 많아 주요 공격 대상이 됩니다.
> Insecure Management Interface에서는 강력한 인증, 암호화, IP 제한 등의 보안 조치가 미흡해 권한이 없는 사용자가 중요 시스템의 제어권을 얻을 수 있습니다. 기본 인증 정보 사용, 암호화되지 않은 통신, 관리 인터페이스의 인터넷 노출 등이 흔한 문제입니다.

## Summary

* [Methodology](#methodology)
* [References](#references)

## Methodology

Insecure Management Interface 취약점은 시스템이나 애플리케이션의 관리 인터페이스를 충분히 보호하지 않을 때 발생합니다. 권한이 없거나 악의적인 의도를 가진 사용자가 관리 인터페이스에 접근해 설정을 변경하거나 민감한 기능을 악용할 수 있습니다. 이러한 인터페이스는 시스템의 유지보수와 모니터링, 제어에 중요한 역할을 하므로 철저히 보호해야 합니다.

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

* **Network Devices**: 기본 인증 정보를 그대로 사용하거나 취약점 패치를 적용하지 않은 라우터, 스위치, 방화벽 등이 해당합니다.
* **Web Applications**: 인증 절차가 없거나 예측하기 쉬운 URL(예를 들어 /admin)로 노출된 관리자 페이지가 해당합니다.
* **Cloud Services**: 인증 절차가 미흡한 API endpoint나 과도한 권한이 부여된 역할이 해당합니다.

## References

* [CAPEC-121: Exploit Non-Production Interfaces - CAPEC - July 30, 2020](https://web.archive.org/web/20260116113320/https://capec.mitre.org/data/definitions/121.html)
* [Exploiting Spring Boot Actuators - Michael Stepankin - February 25, 2019](https://web.archive.org/web/20250116045001/https://www.veracode.com/blog/research/exploiting-spring-boot-actuators)
* [Springboot - Official Documentation - May 9, 2024](https://web.archive.org/web/20140725032126/http://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html)
