# Server Side Template Injection - ASP.NET

> Server-Side Template Injection (SSTI)은 공격자가 서버 측 템플릿에 악성 입력을 삽입해 템플릿 엔진이 서버에서 임의의 코드를 실행하게 할 수 있는 취약점 유형입니다. ASP.NET에서는 사용자 입력을 제대로 정제하지 않고 Razor, ASPX 등의 템플릿에 직접 포함할 때 SSTI가 발생할 수 있습니다.

## Summary

- [ASP.NET Razor](#aspnet-razor)
    - [ASP.NET Razor - Basic Injection](#aspnet-razor---basic-injection)
    - [ASP.NET Razor - Command Execution](#aspnet-razor---command-execution)
- [References](#references)

## ASP.NET Razor

[Official website](https://docs.microsoft.com/en-us/aspnet/web-pages/overview/getting-started/introducing-razor-syntax-c)

> Razor는 웹 페이지에 서버 측 코드(Visual Basic, C#)를 삽입할 수 있는 마크업 구문입니다.

### ASP.NET Razor - Basic Injection

```powershell
@(1+2)
```

### ASP.NET Razor - Command Execution

```csharp
@{
  // C# code
}
```

## References

- [Server-Side Template Injection (SSTI) in ASP.NET Razor - Clément Notin - April 15, 2020](https://web.archive.org/web/20240905143644/http://clement.notin.org/blog/2020/04/15/Server-Side-Template-Injection-(SSTI)-in-ASP.NET-Razor/)
