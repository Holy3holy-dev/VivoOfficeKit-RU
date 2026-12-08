# Vivo Office Kit 7.2.1 — Русская локализация (RU14 · сборка 140110)

Полный русский перевод программы **Vivo Office Kit 7.2.1** для **Windows 64-bit** и **macOS (Apple Silicon M1–M4 / Intel)** с гибридной поддержкой китайских (CN) и глобальных (Global) смартфонов vivo/iQOO, объединённым центром настроек «Aa Шрифт и RU», защитой авторизованных аккаунтов, автопереводом Ассистента V и полным переводом вкладки «Поиск устройства» (а на Windows также с диагностикой USB/ADB, умными быстрыми дельта-обновлениями и русской расшифровкой диктофона).

## 📥 Скачать актуальный релиз (v7.2.1-RU14 · сборка 140110)

| Вариант | Платформа | Описание | Ссылка на скачивание | Размер |
| :--- | :--- | :--- | :--- | :--- |
| **1. Единый установщик (`Setup.exe`)** | Windows x64 | Полная программа 7.2.1 с русским переводом, драйверами (`Everything`, `Dokan2`, службы) и сохранением аккаунтов. Китайскую версию заранее ставить не нужно. | [**Скачать Setup.exe**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Setup.exe) | 652.5 МБ |
| **2. Portable-версия (`Portable.zip`)** | Windows x64 | Портативная сборка 7.2.1 без установки в систему (включает `pcsuite.exe` и деинсталлятор `Удалить-Portable.exe`). | [**Скачать Portable.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Portable.zip) | 647.7 МБ |
| **⚡ Дельта-обновление (`Delta.zip`)** | Windows x64 | База быстрых умных обновлений для уже установленной сборки 7.2.1 (применяется за ~5 секунд прямо из Настроек). | [**Скачать Delta.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Delta.zip) | 21.3 МБ |
| **3. Деинсталлятор Portable** | Windows x64 | Отдельная утилита (`Удалить-Portable.exe`) для остановки служб и удаления Portable-папки (в `Portable.zip` уже встроена). | [**Скачать деинсталлятор**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-RU-Portable-Uninstaller.exe) | 19.5 КБ |
| **4. Установщик перевода для macOS** | macOS 10.13+ (Apple Silicon M1–M4 / Intel) | Универсальный установщик в 1 клик (`Установить.command` + `Восстановить_оригинал.command`) поверх оригинального Vivo Office Kit 7.2.1 CN. Нативное верхнее меню macOS, гибрид CN + Global, центр «Aa Шрифт и RU», автоперевод Ассистента V. Не требует Python/Xcode CLT. | [**Скачать macOS-RU14-Installer.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-macOS-RU14-Installer.zip) | 30.5 МБ |

🔗 [**Страница релиза v7.2.1-RU14 на GitHub Releases**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.2.1-RU14)  
📦 Предыдущая архивная ветка 7.0.6: [`v7.0.6-RU13-R3.2`](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.0.6-RU13-R3.2)

---

## ✨ Что нового в 7.2.1 (RU14 · сборка 140110)

1. **Новая официальная база Vivo Office Kit 7.2.1**:
   - **Шифрование и биометрия (`Windows Hello`):** защита приложения и зашифрованных заметок по отпечатку пальца, лицу или паролю аккаунта, с автоблокировкой через 5 минут после сворачивания.
   - **Новые Заметки (TinyMCE 202612011420):** импорт и экспорт Markdown (`.md`), предпросмотр рендера/исходника, автоопределение Markdown при вставке, оглавление по заголовкам, режим презентации (выход по `Esc`) и избранное.
   - **Новые модули и службы:** окно предпросмотра виртуальной камеры (`camera-preview`), конвертер HEIC, обновлённые `SyncService`, `vivoesService` и нативный `vivoScreen` (`vivoScreenUI.dll` + `vivoScreenLauncher.exe`).
2. **Гибридная поддержка CN + Global и защита аккаунтов**:
   - В `7.2.1` сама Vivo убрала жёсткую USB-блокировку `ro.vivo.product.overseas`, а наша сборка дополняет её per-device картой `isOversea`, мгновенным переключателем QR-кода (`Китай (CN)` ↔ `Глобальный`) и полной изоляцией `appData` для Global (`%APPDATA%\pcsuite-global-root`) с защитой `Cookies` (`defaultSession` + `persist:login`).
3. **Единый центр «Aa Шрифт и RU» в Настройках**:
   - **Aa Шрифт и масштаб:** 9 готовых шрифтов (включая Kabel с кириллицей), любой шрифт Windows или загрузка `.ttf/.otf/.woff2` + регулятор масштаба интерфейса `90%–120%`.
   - **⚙ Приватность и меню:** отключение китайской телеметрии (`buryPoint`/`W688`) со счётчиком, скрытие лишних пунктов левого меню, быстрый переключатель региона аккаунта.
   - **🔧 Диагностика и USB:** живой статус служб (`vivoSyncService`, `vivoesService`, `vivo_remote_watch`, `Everything`, `Dokan2`), список ADB-устройств и пробросов + кнопки **«Починить USB / Сбросить ADB»** и **«Починить службы и драйверы»**.
4. **Полный русский перевод и умные функции**:
   - Переведены все разделы (включая новые строки 7.2.1, вкладку «Поиск устройства» и `vivoControl`), встроен русский Диктофон (Gemini / Groq / встроенная речь Windows + импорт с телефона), автоперевод Ассистента V и Заметок, а также умные дельта-обновления.

---

## 🔐 Контрольные суммы SHA-256 (сборка 140110)

```text
d7ee6f8ee6b8efa43041494608674b22210ff6fd2e48e6d5bdc663508a63c072  VivoOfficeKit-7.2.1-RU14-Delta.zip
169bbe3c1b7c16c641bdb3ad37e8baccae30f88881cc1eb3a62ee9b556c8b8c1  VivoOfficeKit-7.2.1-RU14-Setup.exe
33b8e4b4287580b688516ef07a2ce1a8d895c77b318eed77143d2443b3f913e7  VivoOfficeKit-7.2.1-RU14-Portable.zip
7cccce78a9c2897471eaaf0a4f3a4047e30648352fc5256657eb2874591c2b48  VivoOfficeKit-RU-Portable-Uninstaller.exe
0c3ad015b6e3b97505cd3591fb9e3fc261dad798a4278aa9288703919d705fd5  VivoOfficeKit-7.2.1-macOS-RU14-Installer.zip
```
