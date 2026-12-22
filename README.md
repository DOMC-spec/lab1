# Лабораторная работа по программированию под Windows

В каждой ветке хранится отдельное решение Visual Studio. В `main` находится путеводитель по заданиям. Чтобы получить код, выберите нужную ветку в таблице. В этом репозитории нет готового выпуска GitHub Releases.

![Карта трёх веток с языками и технологиями](docs/branches.svg)

*Схема репозитория. Названия веток приведены точно, в том числе двойная «a» в двух из них.*

| Ветка | Что внутри | Скачать исходники |
| --- | --- | --- |
| [lab1_1](https://github.com/DOMC-spec/lab1/tree/lab1_1) | Консольная утилита с вызовами WinAPI | [ZIP](https://github.com/DOMC-spec/lab1/archive/refs/heads/lab1_1.zip) |
| [laab1_2](https://github.com/DOMC-spec/lab1/tree/laab1_2) | Приложение для работы со списком домов | [ZIP](https://github.com/DOMC-spec/lab1/archive/refs/heads/laab1_2.zip) |
| [laab1_3](https://github.com/DOMC-spec/lab1/tree/laab1_3) | Стартовый проект Windows Forms | [ZIP](https://github.com/DOMC-spec/lab1/archive/refs/heads/laab1_3.zip) |

## 1. Сведения о системе

Программа на C++ выводит время работы Windows, открывает диалог с локальными датой и временем, затем показывает имя компьютера и текущего пользователя. Учитывайте это, если делитесь снимком консоли.

Распакуйте архив `lab1_1`. В **Developer PowerShell for Visual Studio** с установленными инструментами C++ и Windows SDK перейдите в каталог с папкой `лаб 1` и выполните

```powershell
cl.exe /nologo /EHsc /utf-8 /Fe:uptime.exe ".\лаб 1\ConsoleApplication1\ConsoleApplication1\ConsoleApplication1.cpp" user32.lib advapi32.lib
.\uptime.exe
```

## 2. Дома и жилые комплексы

Приложение на C# и Windows Forms показывает таблицу домов. На главной форме можно применять и сбрасывать фильтры, открывать форму добавления и редактирования, удалять выбранную запись. Для хранения данных используется SQL Server LocalDB через `System.Data.SqlClient`.

Распакуйте `laab1_2` и откройте PowerShell в каталоге с папкой `House`. Для сборки нужен .NET 8 SDK или совместимый более новый SDK.

```powershell
dotnet build .\House\House\House.csproj -c Release
```

Для запуска установите .NET Desktop Runtime 8 и LocalDB. В `House/House/DatabaseConnection.cs` указан абсолютный путь к локальной базе. В своей копии укажите доступный путь к учебной `Database1.mdf` вместе с соответствующим журналом. Для проверки операций используйте отдельную копию данных.

```powershell
dotnet run --project .\House\House\House.csproj -c Release --no-build
```

## 3. Заготовка WH

Ветка `laab1_3` содержит проект на C# и Windows Forms для .NET 8. При запуске ожидается пустая `Form1`. Сценариев работы с данными в форме пока нет.

Из каталога с папкой `WH` выполните

```powershell
dotnet build .\WH\WH\WH.csproj -c Release
dotnet run --project .\WH\WH\WH.csproj -c Release --no-build
```

Для всех трёх заданий проверена сборка из исходников на Windows. Работа с записями в LocalDB не проверялась.
