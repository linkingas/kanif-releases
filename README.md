<img src="kanif-icon.svg" width="96" alt="">

# Kanif

Write a bit of code, see the result right away. Kanif is a code playground for Windows, for C#, VB, F# and SQL, with an interface in French for now.

## Download

Get `Kanif-Setup-1.5.0.exe` from the [releases](../../releases/latest).

- Windows 10 or 11, 64-bit
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/); the installer offers to download them if they are missing
- No administrator rights needed
- The installer is not signed: Windows may show a warning

SHA-256: `072cfe96146c2bc7ce52851aaf908be573d566e8750b9a48439b88c957826374`

## What it does

- Run a script or a complete program, and show objects and lists as tables
- Query SQLite, SQL Server, PostgreSQL, MySQL, Oracle, DuckDB, Firebird and ClickHouse
- Use the `DbContext` of an EF Core project
- Complete, fix, modernize and debug code
- Ask Claude for help, if Claude Code is installed and signed in

A script runs with your Windows permissions, without isolation: only run code you trust. When you ask Claude for help, your script is sent to it.

## Terms

Kanif is free. Its source code is not published. See the [terms of use](TERMS.txt) and the [component licenses](COMPONENTS.txt).
