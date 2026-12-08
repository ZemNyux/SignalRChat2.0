# SignalR Chat 2.0

![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=csharp&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-realtime-512BD4?style=flat-square&logo=.net&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-DB-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

Чат реального времени на **ASP.NET Core MVC + SignalR**: вход по имени, обмен сообщениями через Hub, история сообщений хранится в SQL Server.

## Возможности

- Realtime-обмен сообщениями через SignalR Hub (`/chatHub`)
- Страница входа: каждый пользователь выбирает имя (`Chat/Login`)
- Сохранение истории сообщений в SQL Server через EF Core (`EnsureCreated` по модели `ChatMessage`)
- JSON-протокол сохраняет имена свойств как в C#-модели (без camelCase)

## Как попробовать чат с несколькими пользователями

1. Запустить приложение и открыть `https://localhost:<порт>/Chat/Login`
2. Открыть эту же страницу в **нескольких вкладках** браузера — каждая вкладка будет отдельным пользователем со своим именем
3. Писать сообщения и наблюдать синхронную доставку во все вкладки

## Запуск

1. Клонировать репозиторий:
   ```bash
   git clone https://github.com/ZemNyux/SignalRChat2.0.git
   cd SignalRChat2.0
   ```
2. Указать свою строку подключения к SQL Server в `appsettings.json` (`DefaultConnection`).
3. Запустить:
   ```bash
   dotnet run
   ```

## Примечание

В `Program.cs` при старте база пересоздаётся: `db.Database.EnsureDeleted()` + `EnsureCreated()`. Если нужно сохранять историю сообщений между перезапусками — закомментируйте `EnsureDeleted()`.

## Связанные проекты

- [SignalRChat](https://github.com/ZemNyux/SignalRChat) — первая версия чата
- [DrawingChatSignalR](https://github.com/ZemNyux/DrawingChatSignalR) — чат с рисованием в реальном времени
