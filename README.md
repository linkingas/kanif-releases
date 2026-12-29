<img src="kanif-icone.svg" width="96" alt="">

# Kanif

Écris un bout de code, vois le résultat aussitôt. Kanif est un bac à sable pour Windows, en C#, VB, F# et SQL, avec une interface en français.

## Télécharger

Prends `Kanif-Setup-1.5.0.exe` dans les [versions publiées](../../releases/latest).

- Windows 10 ou 11, 64 bits
- [SDK .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0) et [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) ; l'installateur propose de les télécharger s'ils manquent
- Aucun droit d'administrateur nécessaire
- L'installateur n'est pas signé : Windows peut afficher un avertissement

SHA-256 : `072cfe96146c2bc7ce52851aaf908be573d566e8750b9a48439b88c957826374`

## Ce qu'il fait

- Exécuter un script ou un programme complet, et afficher objets et listes en tableaux
- Interroger SQLite, SQL Server, PostgreSQL, MySQL, Oracle, DuckDB, Firebird et ClickHouse
- Utiliser le `DbContext` d'un projet EF Core
- Compléter, corriger, moderniser et déboguer le code
- Demander de l'aide à Claude, si Claude Code est installé et connecté

Un script s'exécute avec tes droits Windows, sans isolation : n'exécute que du code auquel tu fais confiance. Quand tu demandes l'aide de Claude, ton script lui est envoyé.

## Conditions

Kanif est gratuit. Son code source n'est pas publié. Voir les [conditions d'utilisation](CONDITIONS.txt) et les [licences des composants](COMPOSANTS.txt).
