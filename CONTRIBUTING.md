# CONTRIBUTING

PayloadsAllTheThings 팀은 Pull Request를 환영합니다. :heart:

여러분이 알고 있는 payload와 기법도 자유롭게 공유해 주세요!

직접 만나 :beers: 한 잔을 사 주시거나 [sponsor](https://github.com/sponsors/swisskyrepo) 버튼으로 후원하실 수도 있습니다.

## Pull Requests Guidelines

커뮤니티에 최대한 안전한 payload를 제공하기 위해 **모든** Pull Request는 다음 규칙을 준수해야 합니다.

- payload에서 민감하거나 위험한 내용을 제거해야 합니다.
    - Use `id`, and `whoami`, for RCE Proof of Concepts
    - callback을 받을 도메인을 사용자가 직접 지정해야 하는 경우 `[ATTACKER.DOMAIN.TLD]`로 표기합니다. XSSHunter, BurpCollaborator 등이 이에 해당합니다.
    - payload에 IP 주소가 필요하면 `10.10.10.10`과 `10.10.10.11`을 사용합니다.
    - 권한이 높은 사용자 계정은 `Administrator`로, 일반 계정은 `User`로 표기합니다.
    - 예시의 기본 비밀번호로는 `P@ssw0rd`, `Password123`, `password`를 사용합니다.
    - 컴퓨터 이름은 `DC01`, `EXCHANGE01`, `WORKSTATION01` 등 흔히 쓰는 이름을 권장합니다.
- References에는 `author`, `title`, `link`, `date`를 명시해야 합니다.
    - 참고 자료에 더 이상 접근할 수 없다면 [Wayback Machine](https://web.archive.org/)을 이용하세요.
    - 날짜는 `Month Number, Year` 형식으로 작성합니다. 예를 들면 `December 25, 2024`입니다.
    - GitHub 저장소를 인용할 때는 `[author/tool](https://github.com/URL) - Description` 형식을 따릅니다.

문서의 일관성을 유지하고 Markdown 작성 규칙을 지키기 위해 모든 Pull Request를 `markdownlint`로 검사합니다. 다음 Docker 명령어로 로컬에서도 파일을 검사할 수 있습니다.

```ps1
docker run -v $PWD:/workdir davidanson/markdownlint-cli2:v0.15.0 "**/*.md" --config .github/.markdownlint.json --fix
```

## Techniques Folder

각 섹션에는 다음 파일과 폴더가 있어야 합니다. 새 기법을 소개하는 폴더를 만들 때는 `_template_vuln` 폴더를 활용하세요.

- **README.md**: 취약점 설명, 악용 방식 및 여러 가지 payload 예시를 담습니다. 자세한 형식은 아래에서 설명합니다.
- **Intruder**: Burp Intruder에 사용하는 파일 모음입니다.
- **Images**: README.md에 삽입할 이미지를 보관합니다.
- **Files**: README.md에서 참조하는 파일을 보관합니다.

## README.md Format

새 취약점 문서를 작성할 때는 [_template_vuln/](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/_template_vuln/) 예시 폴더를 활용하세요. 기본 문서는 [README.md](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/_template_vuln/README.md)입니다. 취약점의 이름과 설명을 먼저 적고, 주요 섹션으로 연결되는 링크를 Summary 목차에 정리합니다.

- **Tools**: 관련 도구의 저장소 링크와 간단한 설명을 나열합니다.
- **Methodology**: 접근 방식을 간략히 설명하고 각 단계를 보여 주는 코드 예시를 제공합니다.
- **Labs**: 유사한 취약점을 실습할 수 있는 온라인 플랫폼과 각 실습 링크를 소개합니다.
- **References**: 취약점의 배경이나 관련 사례를 다룬 블로그 글, 기사 등 외부 자료를 정리합니다.
