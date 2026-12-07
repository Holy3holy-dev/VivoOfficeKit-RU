# Vivo Office Kit 7.2.1 — Русская локализация (RU14 · сборка 140108)

Полный русский перевод программы **Vivo Office Kit 7.2.1** для **Windows 64-bit** с гибридной поддержкой китайских (CN) и глобальных (Global) смартфонов vivo/iQOO, объединённым центром настроек «Aa Шрифт и RU», защитой авторизованных аккаунтов, диагностикой и починкой USB/ADB, умными быстрыми дельта-обновлениями через GitHub, русской расшифровкой записей диктофона (Gemini / Groq / Windows) и переводом Ассистента V, заметок и вкладки «Поиск устройства».

## 📥 Скачать актуальный релиз (v7.2.1-RU14 · сборка 140108)

| Вариант | Платформа | Описание | Ссылка на скачивание | Размер |
| :--- | :--- | :--- | :--- | :--- |
| **1. Единый установщик (`Setup.exe`)** | Windows x64 | Полная программа 7.2.1 с русским переводом, драйверами (`Everything`, `Dokan2`, службы) и сохранением аккаунтов. Китайскую версию заранее ставить не нужно. | [**Скачать Setup.exe**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Setup.exe) | 652.5 МБ |
| **2. Portable-версия (`Portable.zip`)** | Windows x64 | Портативная сборка 7.2.1 без установки в систему (включает `pcsuite.exe` и деинсталлятор `Удалить-Portable.exe`). | [**Скачать Portable.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Portable.zip) | 647.7 МБ |
| **⚡ Дельта-обновление (`Delta.zip`)** | Windows x64 | База быстрых умных обновлений для уже установленной сборки 7.2.1 (применяется за ~5 секунд прямо из Настроек). | [**Скачать Delta.zip**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-7.2.1-RU14-Delta.zip) | 21.3 МБ |
| **3. Деинсталлятор Portable** | Windows x64 | Отдельная утилита (`Удалить-Portable.exe`) для остановки служб и удаления Portable-папки (в `Portable.zip` уже встроена). | [**Скачать деинсталлятор**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/download/v7.2.1-RU14/VivoOfficeKit-RU-Portable-Uninstaller.exe) | 19.5 КБ |

🔗 [**Страница релиза v7.2.1-RU14 на GitHub Releases**](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.2.1-RU14)  
📦 Предыдущая ветка 7.0.6 (включая экспериментальный пакет для macOS): [`v7.0.6-RU13-R3.2`](https://github.com/Holy3holy-dev/VivoOfficeKit-RU/releases/tag/v7.0.6-RU13-R3.2)

---

## ✨ Что нового в 7.2.1 (RU14 · сборка 140108)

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

## 🔐 Контрольные суммы SHA-256 (сборка 140108)

```text
17cabae2e90bc9de90d58eba497d654cb88b9e117c6ea784de77672f75badcbb  VivoOfficeKit-7.2.1-RU14-Delta.zip
4e2d971aaca7a8724c26fc3897d677891effd6634ab5439465ea41a38c5821ec  VivoOfficeKit-7.2.1-RU14-Setup.exe
2d0fe2a57a711a2ebbef6748f7b53bc68f094aef7915b8a91ce19cc9341142a7  VivoOfficeKit-7.2.1-RU14-Portable.zip
7cccce78a9c2897471eaaf0a4f3a4047e30648352fc5256657eb2874591c2b48  VivoOfficeKit-RU-Portable-Uninstaller.exe
```
