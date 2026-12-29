<img src="kanif-icon.svg" width="96" alt="">

# Kanif

Write a bit of code, see the result right away. Kanif is a code playground for Windows, for C#, VB, F# and SQL, with an interface in English or French.

## Download

Get `Kanif-Setup-1.6.1.exe` from the [releases](../../releases/latest).

- Windows 10 or 11, 64-bit
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/); the installer offers to download them if they are missing
- No administrator rights needed
- The installer is not signed: Windows may show a warning

SHA-256: `52df60da951cebafbf1ec69cc89d326f25483098c8343138117d849c5e3be024`

The interface is in English by default. To switch to French: **Settings › Language**.

## What it does

- Run a script or a complete program, and show objects and lists as tables
- Query SQLite, SQL Server, PostgreSQL, MySQL, Oracle, DuckDB, Firebird and ClickHouse
- Use the `DbContext` of an EF Core project
- Complete, fix, modernize and debug code
- Ask Claude for help, if Claude Code is installed and signed in

A script runs with your Windows permissions, without isolation: only run code you trust. When you ask Claude for help, your script is sent to it.

## Terms

Kanif is free. Its source code is not published. See the [terms of use](TERMS.txt) and the [component licenses](COMPONENTS.txt).
