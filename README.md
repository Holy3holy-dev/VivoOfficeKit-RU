# Vivo Office Kit 7.0.6 — Русская локализация (RU13 R3.2 · сборка 130317)

Полный русский перевод программы **Vivo Office Kit 7.0.6** для **Windows** и **macOS** с гибридной поддержкой китайских (CN) и глобальных (Global) смартфонов vivo/iQOO, встроенным выбором шрифта интерфейса, автообновлением перевода через GitHub, русской расшифровкой записей диктофона (Gemini / Groq / Windows) и переводом Ассистента V, заметок и вкладки «Поиск устройства».

## 📥 Скачать актуальный релиз (v7.0.6-RU13-R3.2 · сборка 130317)

| Вариант | Платформа | Описание | Ссылка на скачивание | Размер |
| :--- | :--- | :--- | :--- | :--- |
| **1. Единый установщик (`Setup.exe`)** | Windows | Полная программа с русским переводом, драйверами (`Everything`, `Dokan2`, службы) и стандартным мастером установки. Китайскую версию заранее ставить не нужно. | [**Скачать Setup.exe**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.0.6-RU13-R3.2/VivoOfficeKit-7.0.6-RU13-R3.2-Setup.exe) | 715.1 МБ |
| **⚡ Быстрое умное обновление (`Delta.zip`)** | Windows | Для уже установленной русской сборки 7.0.6 (автоматически скачивается кнопкой «Проверить наличие обновлений» с сохранением аккаунтов). | [**Скачать Delta.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.0.6-RU13-R3.2/VivoOfficeKit-7.0.6-RU13-R3.2-Delta.zip) | 4.2 МБ |
| **2. Portable-версия (`Portable.zip`)** | Windows | Портативная сборка без установки в систему (включает `pcsuite.exe` и деинсталлятор `Удалить-Portable.exe`). | [**Скачать Portable.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.0.6-RU13-R3.2/VivoOfficeKit-7.0.6-RU13-R3.2-Portable.zip) | 778.1 МБ |
| **3. Русификатор (`All-in-One.7z`)** | Windows | Для уже установленной китайской версии 7.0.6 (`Установить-перевод.exe` + единая папка `payload`). | [**Скачать All-in-One.7z**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.0.6-RU13-R3.2/VivoOfficeKit-7.0.6-RU13-R3.2-All-in-One.7z) | 149.8 МБ |
| **4. Русификатор для macOS (`.zip`)** | macOS (Apple Silicon + Intel) | Интерактивный установщик русского перевода для официального Vivo Office Kit 7.0.6 macOS с автоматической локальной переподписью. | [**Скачать для macOS**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.0.6-RU13-R3.2/VivoOfficeKit-7.0.6-macOS-RU13-R3.2-Installer.zip) | 17.7 МБ |
| **5. Деинсталлятор Portable** | Windows | Отдельная утилита (`Удалить-Portable.exe`) для остановки фоновых служб и удаления старой Portable-папки (в новый `Portable.zip` уже встроена). | [**Скачать деинсталлятор**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.0.6-RU13-R3.2/VivoOfficeKit-RU-Portable-Uninstaller.exe) | 19.5 КБ |

🔗 [**Страница релиза на GitHub Releases**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.0.6-RU13-R3.2)

---

## ✨ Что нового и исправлено в RU13 R3.2 (сборка 130317)

1. **Гибридная поддержка китайских (CN) и глобальных (Global) устройств vivo/iQOO в одном приложении**:
   - **Бесшовный USB:** снят фильтр `ro.vivo.product.overseas` — программа автоматически определяет тип подключённого по кабелю телефона (CN или Global) и передаёт правильный флаг `isOversea` без переключений.
   - **Мгновенный переключатель QR-кода (Wi-Fi):** прямо под QR-кодом подключения появился тумблер **«Китай (CN) | Глобальный»**, перегенерирующий QR-код на лету без перезапуска программы (можно подключать CN и Global устройства одновременно).
   - **Раздельные профили аккаунта vivo:** в **Настройки → Общие настройки** добавлен опциональный переключатель **«Регион аккаунта vivo»** (`%APPDATA%\pcsuite` для CN и `%APPDATA%\pcsuite-global` для Global), чтобы аккаунты и кэш никогда не конфликтовали.
2. **Встроенный выбор шрифта интерфейса прямо в Настройках**:
   - Вместо китайского пункта «Обратная связь» в левом меню Настроек появился родной раздел **«Шрифт интерфейса»** (плюс быстрая карточка в «Общих настройках»).
   - Готовые пресеты: **Inter**, **Системный Windows (Segoe UI)**, **Kabel** (со встроенной кириллицей), **Tahoma**, **Verdana**, **Arial**, **Calibri**, **Georgia**, **Consolas**, ввод любого шрифта Windows или загрузка своего файла (`.ttf` / `.otf` / `.woff2`) без перезапуска.
3. **Исправлен «Удалённый доступ к файлам» (FileSearch / `vivo_remote_service`)**:
   - В `Setup.exe` и `Portable` добавлена автоматическая установка и запуск службы **Everything**, драйвера **Dokan2** и регистрация совместимого ключа реестра `Uninstall\pcsuite`.
4. **Надёжная установка и автообновление через GitHub**:
   - Встроенная проверка и загрузка обновлений через **Настройки → Версия → «Проверить наличие обновлений»** (выбор между `Setup.exe` и `Portable.zip`).
   - Исправлена установка драйверов (`pnputil.exe`) в Portable на 64-битной Windows (автовыбор `Sysnative` вместо `SysWOW64`).
   - Автоматическая остановка службы `Everything` и всех фоновых процессов (`Everything.exe`, `vivo_file_drag.exe`, `vivo_remote_watch.exe`, `vivoControl`, `vivoesService`) перед обновлением или удалением.
   - Отключён тихий китайский `HotUpgradeManager`, сбрасывавший русский перевод.
5. **Полный перевод всех разделов и ускорение Диктофона**:
   - Полностью переведены интерфейс, экран трансляции `vivoControl`, вкладка **«Поиск устройства»** (включая окно «Рекомендации по защите устройства») и системные уведомления.
   - Ускорена русская транскрибация и структурирование записей Диктофона (Gemini 2.5 / 2.0 Flash, Groq, встроенное распознавание Windows).

---

## 🔄 Как обновиться

- **Из самой программы:** откройте **Настройки → Версия → «Проверить наличие обновлений»**, выберите `Setup.exe` или `Portable.zip` — все настройки, устройства и выбранный шрифт сохранятся.
- **Вручную:** скачайте нужный файл из таблицы выше и запустите поверх установленной версии.

---

## 🔐 Контрольные суммы SHA-256 (сборка 130317)

```text
523df4932c8075fd946afcc7455a2d28a6ea5c90fa6263fadba4f9fd88466d47  VivoOfficeKit-7.0.6-RU13-R3.2-Delta.zip
fef0e9a02200ab8d46aa57bf3ffa0b2a4258684ef401d796c4b3eeae51c2f95c  VivoOfficeKit-7.0.6-RU13-R3.2-Setup.exe
b36ac589ceb4a6faf39a5a416bed56960cbcfebb5a702adaabf9ff75db3fa410  VivoOfficeKit-7.0.6-RU13-R3.2-Portable.zip
458401ccf6519e58086b6241b19b8bd397dd8c4c9157d8739601a1637be65c13  VivoOfficeKit-7.0.6-RU13-R3.2-All-in-One.7z
d6ef4b8742c65e6818c79ae7699d3b4705e41f514ebfaf8b5d9f9cbaca69468b  VivoOfficeKit-7.0.6-macOS-RU13-R3.2-Installer.zip
7cccce78a9c2897471eaaf0a4f3a4047e30648352fc5256657eb2874591c2b48  VivoOfficeKit-RU-Portable-Uninstaller.exe
```
