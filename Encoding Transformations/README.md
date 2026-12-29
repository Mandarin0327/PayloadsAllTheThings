# Encoding and Transformations

> Encoding and Transformations는 데이터의 본래 의미를 유지하면서 표현 방식이나 전송 방식을 바꾸는 기법입니다. 대표적인 예로 URL encoding, Base64, HTML entity encoding, Unicode 변환이 있습니다. 공격자는 이러한 기법을 입력 필터 우회, Web Application Firewall 탐지 회피, 입력값 정제 절차 무력화 등에 악용합니다.

## Summary

* [Unicode](#unicode)
    * [Unicode Normalization](#unicode-normalization)
    * [Punycode](#punycode)
* [Base64](#base64)
* [Labs](#labs)
* [References](#references)

## Unicode

Unicode는 전 세계 거의 모든 문자 체계의 텍스트를 표현하는 범용 문자 인코딩 표준입니다. 글자, 숫자, 기호, 이모지 등 각 문자에는 고유한 코드 포인트가 부여됩니다. 예를 들어 "A"의 코드 포인트는 U+0041입니다. UTF-8과 UTF-16 같은 Unicode 인코딩 형식은 이 코드 포인트를 바이트로 저장하는 방식을 정의합니다.

### Unicode Normalization

Unicode normalization은 서로 동등한 문자가 메모리에서 동일하게 표현되도록 Unicode 텍스트를 표준 형식으로 변환하는 과정입니다.

[Unicode Normalization reference table](https://appcheck-ng.com/wp-content/uploads/unicode_normalization.html)

* **NFC** (Normalization Form Canonical Composition) - 분해된 문자 시퀀스를 가능한 경우 미리 조합된 문자로 합칩니다.
* **NFD** (Normalization Form Canonical Decomposition) - 문자를 기본 문자와 결합 부호로 분해합니다.
* **NFKC** (Normalization Form Compatibility Composition) - NFC와 비슷하지만 호환 관계에 있는 문자도 동등한 형태로 변환하므로 모양이나 서식이 바뀔 수 있습니다.
* **NFKD** (Normalization Form Compatibility Decomposition) - NFD와 비슷하지만 호환 문자까지 분해합니다.

| Character     | Payload               | After Normalization   |
| ------------- | --------------------- | --------------------- |
| `‥` (U+2025)  | `‥/‥/‥/etc/passwd`    | `../../../etc/passwd` |
| `︰` (U+FE30) | `︰/︰/︰/etc/passwd` | `../../../etc/passwd` |
| `＇` (U+FF07) | `＇ or ＇1＇=＇1`     | `' or '1'='1`         |
| `＂` (U+FF02) | `＂ or ＂1＂=＂1`     | `" or "1"="1`         |
| `﹣` (U+FE63) | `admin'﹣﹣`          | `admin'--`            |
| `。` (U+3002) | `domain。com`         | `domain.com`          |
| `／` (U+FF0F) | `／／domain.com`      | `//domain.com`        |
| `＜` (U+FF1C) | `＜img src=a＞`       | `<img src=a/>`        |
| `﹛` (U+FE5B) | `﹛﹛3+3﹜﹜`         | `{{3+3}}`             |
| `［` (U+FF3B) | `［［5+5］］`         | `[[5+5]]`             |
| `＆` (U+FF06) | `＆＆whoami`          | `&&whoami`            |
| `ｐ` (U+FF50) | `shell.ｐʰｐ`         | `shell.php`           |
| `ʰ` (U+02B0)  | `shell.ｐʰｐ`         | `shell.php`           |
| `ª` (U+00AA)  | `ªdmin`               | `admin`               |

```py
import unicodedata
string = "ᴾᵃʸˡᵒᵃᵈˢ𝓐𝓵𝓵𝕋𝕙𝕖𝒯𝒽𝒾𝓃ℊ𝓈"
print ('NFC: ' + unicodedata.normalize('NFC', string))
print ('NFD: ' + unicodedata.normalize('NFD', string))
print ('NFKC: ' + unicodedata.normalize('NFKC', string))
print ('NFKD: ' + unicodedata.normalize('NFKD', string))
```

### Punycode

Punycode는 영문자, 숫자, 하이픈 등 제한된 ASCII 문자만으로 비ASCII 문자와 기호, 다양한 문자 체계의 글자를 포함한 Unicode 문자를 표현하는 방식입니다.

It's mainly used in the Domain Name System (DNS), which traditionally supports only ASCII. Punycode allows internationalized domain names (IDNs), so that domain names can include characters from many languages by converting them into a safe ASCII form.

| Visible in Browser (IDN support) | Actual ASCII (Punycode) |
| -------------------------------- | ----------------------- |
| раypal.com                       | xn--ypal-43d9g.com      |
| paypal.com                       | paypal.com              |

In MySQL, similar character are treated as equal. This behavior can be abused in Password Reset, Forgot Password, and OAuth Provider sections.

```sql
SELECT 'a' = 'ᵃ';
+-------------+
| 'a' = 'ᵃ'   |
+-------------+
|           1 |
+-------------+
```

This trick works the SQL query uses `COLLATE utf8mb4_0900_as_cs`.

```sql
SELECT 'a' = 'ᵃ' COLLATE utf8mb4_0900_as_cs;
+----------------------------------------+
| 'a' = 'ᵃ' COLLATE utf8mb4_0900_as_cs   |
+----------------------------------------+
|                                      0 |
+----------------------------------------+
```

## Base64

Base64 encoding is a method for converting binary data (like images or files) or text with special characters into a readable string that uses only ASCII characters (A-Z, a-z, 0-9, +, and /). Every 3 bytes of input are divided into 4 groups of 6 bits and mapped to 4 Base64 characters. If the input isn't a multiple of 3 bytes, the output is padded with `=` characters.

```ps1
echo -n admin | base64                            
YWRtaW4=

echo -n YWRtaW4= | base64 -d
admin
```

## Labs

* [NahamCon - Puny-Code: 0-Click Account Takeover](https://github.com/VoorivexTeam/white-box-challenges/tree/main/punycode)
* [PentesterLab - Unicode and NFKC](https://pentesterlab.com/exercises/unicode-transform)

## References

* [Puny-Code, 0-Click Account Takeover - Voorivex - June 1, 2025](https://web.archive.org/web/20251211233427/https://blog.voorivex.team/puny-code-0-click-account-takeover)
* [Unicode normalization vulnerabilities - Lazar - September 30, 2021](https://web.archive.org/web/20251224043224/https://lazarv.com/posts/unicode-normalization-vulnerabilities/)
* [Unicode Normalization Vulnerabilities & the Special K Polyglot - AppCheck - September 2, 2019](https://web.archive.org/web/20190916002602/https://appcheck-ng.com/unicode-normalization-vulnerabilities-the-special-k-polyglot/)
* [WAF Bypassing with Unicode Compatibility - Jorge Lajara - February 19, 2020](https://web.archive.org/web/20251230185141/https://jlajara.gitlab.io/Bypass_WAF_Unicode)
* [When "Zoë" !== "Zoë". Or why you need to normalize Unicode strings - Alessandro Segala - March 11, 2019](https://web.archive.org/web/20260128220322/https://withblue.ink/2019/03/11/why-you-need-to-normalize-unicode-strings.html)
