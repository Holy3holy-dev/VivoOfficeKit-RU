# Vivo Office Kit 7.2.1 — Русская локализация (RU14 · сборка 140100)

Полный русский перевод программы **Vivo Office Kit 7.2.1** для **Windows 64-bit** с гибридной поддержкой китайских (CN) и глобальных (Global) смартфонов vivo/iQOO, объединённым центром настроек «Aa Шрифт и RU», защитой авторизованных аккаунтов, диагностикой и починкой USB/ADB, умными быстрыми дельта-обновлениями через GitHub, русской расшифровкой записей диктофона (Gemini / Groq / Windows) и переводом Ассистента V, заметок и вкладки «Поиск устройства».

## 📥 Скачать актуальный релиз (v7.2.1-RU14 · сборка 140100)

| Вариант | Платформа | Описание | Ссылка на скачивание | Размер |
| :--- | :--- | :--- | :--- | :--- |
| **1. Единый установщик (`Setup.exe`)** | Windows x64 | Полная программа 7.2.1 с русским переводом, драйверами (`Everything`, `Dokan2`, службы) и сохранением аккаунтов. Китайскую версию заранее ставить не нужно. | [**Скачать Setup.exe**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Setup.exe) | 652.5 МБ |
| **2. Portable-версия (`Portable.zip`)** | Windows x64 | Портативная сборка 7.2.1 без установки в систему (включает `pcsuite.exe` и деинсталлятор `Удалить-Portable.exe`). | [**Скачать Portable.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Portable.zip) | 647.7 МБ |
| **⚡ Дельта-обновление (`Delta.zip`)** | Windows x64 | База быстрых умных обновлений для уже установленной сборки 7.2.1 (применяется за ~5 секунд прямо из Настроек). | [**Скачать Delta.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Delta.zip) | 17.3 МБ |
| **3. Деинсталлятор Portable** | Windows x64 | Отдельная утилита (`Удалить-Portable.exe`) для остановки служб и удаления Portable-папки (в `Portable.zip` уже встроена). | [**Скачать деинсталлятор**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-RU-Portable-Uninstaller.exe) | 19.5 КБ |

🔗 [**Страница релиза v7.2.1-RU14 на GitHub Releases**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.2.1-RU14)  
📦 Предыдущая ветка 7.0.6 (включая экспериментальный пакет для macOS): [`v7.0.6-RU13-R3.2`](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.0.6-RU13-R3.2)

---

## ✨ Что нового в 7.2.1 (RU14 · сборка 140100)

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

## 🔐 Контрольные суммы SHA-256 (сборка 140100)

```text
8bbec4b2495e28d76032f1597e5b9359087579fa06f69412c33d6c1e2d60050a  VivoOfficeKit-7.2.1-RU14-Delta.zip
990e3e3898791e913ca4eec41663743b2b7b2d4c732d6108d5dfbaa6089df101  VivoOfficeKit-7.2.1-RU14-Setup.exe
06dd1f50d3512274848d00373dcd9f90d36a839f815c00bcaab2c2d80dc941ca  VivoOfficeKit-7.2.1-RU14-Portable.zip
7cccce78a9c2897471eaaf0a4f3a4047e30648352fc5256657eb2874591c2b48  VivoOfficeKit-RU-Portable-Uninstaller.exe
```
