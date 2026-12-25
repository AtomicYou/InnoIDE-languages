# Дополнительные языки для InnoIDE

В стандартную настольную сборку входят Python, Java, C, C++, Rust и Kotlin. Здесь опубликованы дополнительные модули для Arduino, Zonnon и C#.

## Установка в InnoIDE

1. Откройте **Создать проект → Добавить язык** или **Окружение и настройки → Языковые модули → Добавить язык**.
2. Начиная с 0.4.0 Alpha 3 в поле GitHub уже указан `AtomicYou/InnoIDE-languages`. В Alpha 2 вставьте адрес вручную.
3. Нажмите **Получить каталог**, выберите язык и нажмите **Установить**.
4. Проверьте источник и подтвердите установку. После выбора всех нужных языков нажмите **Перезапустить InnoIDE**.

## Пакеты

Каждый модуль добавляет поддержку файлов, шаблон и команды сборки или запуска. Инструменты в правом столбце устанавливаются отдельно.

| Язык | Скачать пакет | Что нужно для запуска |
| --- | --- | --- |
| Arduino / Iskra Uno | [innoide-arduino.json](https://github.com/AtomicYou/InnoIDE-languages/releases/latest/download/innoide-arduino.json) | Arduino CLI и платформа платы. Для Uno требуется `arduino:avr` |
| Zonnon | [innoide-zonnon.json](https://github.com/AtomicYou/InnoIDE-languages/releases/latest/download/innoide-zonnon.json) | Windows, .NET Framework, `zc.exe` и `Zonnon.RTL.dll` рядом с ним |
| C# | [innoide-csharp.json](https://github.com/AtomicYou/InnoIDE-languages/releases/latest/download/innoide-csharp.json) | .NET SDK с поддержкой `net8.0` |

Для установки без сети скачайте нужный JSON из таблицы и перенесите на компьютер. Откройте **Добавить язык → Установить из файла**. [Файл каталога](https://github.com/AtomicYou/InnoIDE-languages/releases/latest/download/innoide-catalog.json) содержит список модулей, размеры и контрольные суммы SHA-256. Для установки выбирайте файл конкретного языка.

## Проверка пакетов

Модули содержат исполняемый код CommonJS и получают права текущего пользователя при загрузке. Устанавливайте их только из источников, которым доверяете. При установке через каталог IDE проверяет размер и SHA-256 пакета, совместимость API и конфликты расширений файлов.

[Последний выпуск](https://github.com/AtomicYou/InnoIDE-languages/releases/latest) содержит те же четыре JSON-файла, что и соответствующая версия в репозитории. Поддерживается формат каталога 1 и API модулей 1.
