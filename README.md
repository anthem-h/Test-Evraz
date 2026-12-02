# Тестовое задание для компании «Евраз»

**Задача:** RPA-процесс на Primo Studio (шаблон REFramework) для поиска выписок на портале ФНС (egrul.nalog.ru) по ИНН и формирования итогового Excel-отчёта. Полное описание в файле `Условие.docx`.

## Схема процесса
<p align="center">
  <img src="scheme.png" alt="Схема">
</p>

**Архитектура:**
1. **Инициализация** — чтение `Data/Config.xlsx`, подготовка данных.
2. **Web (процесс)** — поиск на egrul.nalog.ru, загрузка выписок в `Downloads_RPA` (по умолчанию) и перемещение по папкам.
3. **Excel (результат)** — парсинг отчётов из `mainFolder`, сверка, группировка и запись в результирующую таблицу. `ClosedXML`, единый файл результата по пути `resultFilePath`.

**Особенности:**
- Транзакции — из `Справочник.xlsx` (`guidePath`), по одной на `TransactionNumber`.
- Все пути и параметры — в `Data/Config.xlsx`.
- Исключения: `BusinessException` (без повторов), `SystemException` (до 2 повторов, стоп при 2 подряд), `Success` — фиксация результата.
- Финал — закрытие приложений, очистка папки загрузок.

**Запуск:** клонировать репозиторий → настроить `Config.xlsx` → проверить Primo Studio и расширение в Chrome → запустить `Main.ltw` → забрать результат по `resultFilePath`.
```bash
https://github.com/anthem-h/Test-Evraz.git
```

## Пример результата
<p align="center">
  <img src="result.png" alt="Итоговый excel-файл">
</p>
<p align="center">
  <img src="result_web.png" alt="Результат Web загрузки">
</p>

**Стек:** Primo Studio, REFramework (Excel), Chrome, MS Excel. Документация — `Техническая_документация_RPA.docx`.
