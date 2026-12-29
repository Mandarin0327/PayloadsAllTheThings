# Mercurial

> Mercurial은 효율성과 확장성을 고려해 설계한 분산 버전 관리 시스템(DVCS)입니다. 수은의 원소 기호에서 따온 hg라는 이름으로도 불립니다. Matt Mackall이 개발해 2005년에 처음 공개했으며, 빠르고 사용법이 간단하며 대규모 코드베이스도 처리할 수 있다는 점으로 알려져 있습니다.

## Summary

* [Tools](#tools)
    * [rip-hg.pl](#rip-hgpl)
* [References](#references)

## Tools

### rip-hg.pl

* [kost/dvcs-ripper/master/rip-hg.pl](https://raw.githubusercontent.com/kost/dvcs-ripper/master/rip-hg.pl) - Rip web accessible (distributed) version control systems: SVN/GIT/HG...

    ```powershell
    docker run --rm -it -v /path/to/host/work:/work:rw k0st/alpine-dvcs-ripper rip-hg.pl -v -u
    ```

## References

* [my-chemical-romance - siunam - February 13, 2023](https://web.archive.org/web/20250712102012/https://siunam321.github.io/ctf/LA-CTF-2023/Web/my-chemical-romance/)
