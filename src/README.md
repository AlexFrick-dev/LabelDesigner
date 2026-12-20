# Библиотеки .NET

Библиотеки на C# и .NET 10 будут поставляться через NuGet. Приложение сможет генерировать ZPL локально без веб-сервера, редактора и подключения к базе данных.

| Библиотека | Назначение |
|---|---|
| [LabelDesigner.Core](LabelDesigner.Core/README.md) | Модель этикетки, чтение JSON, проверка и подстановка значений |
| [LabelDesigner.Zpl](LabelDesigner.Zpl/README.md) | Генерация команд принтера |
| [LabelDesigner.Preview](LabelDesigner.Preview/README.md) | Получение изображения этикетки из ZPL |

Для рабочего места достаточно Core и Zpl. Приложение с предпросмотром дополнительно подключит Preview.
