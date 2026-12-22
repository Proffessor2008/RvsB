RED//BLUE — RvB Console 0.1.0 (Windows x64)

Состав поставки:
  RVB-Console_0.1.0_x64-setup.exe — установщик (NSIS, currentUser, RU/EN)
  rvb-desktop.exe — portable release-версия (тот же exe, что внутри установщика)
  SHA256SUMS.txt — контрольные суммы SHA-256

Установка:
  1. Запустите RVB-Console_0.1.0_x64-setup.exe.
  2. Установка идёт для текущего пользователя, без прав администратора,
     в %LOCALAPPDATA%\RvB Console; создаётся ярлык в меню Пуск (папка RED BLUE).
  3. WebView2: если runtime уже установлен (обычно в Windows 11), установщик
     его не трогает; иначе встроенный bootstrapper скачает и поставит runtime
     (нужен интернет).
  4. Установщик не подписан сертификатом: Windows SmartScreen может показать
     предупреждение «Неизвестный издатель» — выберите «Подробнее» →
     «Выполнить в любом случае».

Тихая установка: RVB-Console_0.1.0_x64-setup.exe /S
Удаление: Параметры → Приложения → RvB Console (uninstall.exe в папке установки).

Проверка portable-версии: rvb-desktop.exe --help не предусмотрен; запуск из
ASCII-пути (например, %LOCALAPPDATA%\RvB\runtime) рекомендуется, если путь
к папке содержит кириллицу.

Сборка: npx tauri build (release, NSIS; профиль opt-level=s + thin LTO + strip + panic=abort).
Исходный exe: 6 281 216 Б; установщик: 3 961 139 Б.

Версия включает режим «Хардкор (Чистый терминал / Bare Terminal)» и исправление закрытия меню выбора режима (X / Esc / клик по фону в online-idle).
