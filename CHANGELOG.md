# Release notes / История версий

## 1.81 / TV 0.30 — актуальные версии / current releases

**RU.** В настройках телефона восстановлен единый переключатель автоматической проверки и загрузки обновлений, как на ТВ.

**EN.** Restored a single automatic check-and-download toggle in phone settings, consistent with TV.

## 1.80 / TV 0.30 — заменена версией 1.81 / superseded by 1.81

**RU.** Повышена надёжность загрузки обновлений: повторные попытки при временных ошибках сети, восстановление загрузки и понятные сообщения об ошибках. Проверка при запуске и восстановлении сети учитывает настройки пользователя. На ТВ возвращён единый переключатель автоматической проверки и загрузки.

**Важно:** если старая версия не скачивает обновление, [установите Tivrenza 1.81](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-181/tivrenza-phone-production-181.apk) поверх имеющегося приложения. Для ТВ 0.28 используйте встроенный модуль 0.30 из новой версии телефона или [APK TV 0.30](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk). Не удаляйте приложение.

**EN.** Improved update reliability: retries after temporary network errors, download recovery and clearer error messages. Checks on launch and network recovery respect user settings. Restored a single check-and-download toggle on TV.

**Important:** if an older app cannot download an update, [install Tivrenza 1.81](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-181/tivrenza-phone-production-181.apk) over the installed version. For TV 0.28, use the bundled 0.30 module or [TV 0.30 APK](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk). Do not uninstall.

## 1.78 / TV 0.28 — предыдущая публичная версия / previous public release

**RU.** Исправлена ошибка загрузки обновлений через GitHub.

> **Важно для пользователей более ранних версий.** Если встроенная загрузка обновления завершается ошибкой, [скачайте APK Tivrenza 1.78](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-178/tivrenza-phone-production-178.apk) и установите поверх старой версии, не удаляя приложение.

**EN.** Fixed an update download error through GitHub.

> **Important for older versions:** If the in-app update download fails, [download Tivrenza 1.78 APK](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-178/tivrenza-phone-production-178.apk) and install it over the existing app without uninstalling.

## 1.77 / TV 0.28 — предыдущая публичная версия / previous public release

### Русский — изменения с 1.64

- Постер текущей раздачи на карточке плеера, если он доступен на TorrServer; кеширование изображений и поддержка HTTP/HTTPS. Без пустого места при отсутствии постера.
- Привязка метаданных к текущему воспроизведению, включая внешние плееры: точное совпадение названия или идентификатора без произвольного выбора другой раздачи.
- Компактные графические обозначения разрешения, видеокодеков, SDR, HDR10/HDR10+, Dolby Vision, HLG, 3D и других форматов из доступного описания; дополнительные сведения об озвучке и дорожках.
- Сиды, пиры, процент заполнения кеша и подробная информация по кнопке ⓘ. При поддержке сервером — однократный анализ выбранного файла по запросу, с сохранением результата.
- Более стабильная карточка воспроизведения: крупный постер, лаконичные строки, фиксированное место для времени окончания, единицы GB/MB и компактная прокручиваемая полоса значков.
- Добавление .torrent и Magnet через одну графическую кнопку с понятным меню.

### English — changes since 1.64

- Current torrent artwork on the playback card when available from TorrServer, cached and loaded via HTTP/HTTPS. No empty artwork placeholder.
- Safer metadata matching for external playback using a matching identity or unambiguous title.
- Compact graphic badges for explicit resolution, video codecs, SDR, HDR10/HDR10+, Dolby Vision, HLG, 3D and other available format tags; additional audio and track information.
- Seeders, peers, cache occupancy percentage and detailed information via ⓘ. On supported servers, one on-demand file analysis with a saved result.
- More stable playback layout, larger artwork, concise labels, reserved finish-time space, GB/MB units and a horizontally scrollable badge strip.
- One compact torrent/Magnet menu.

**RU.** Поддержка анализа зависит от сервера, значки не подтверждают активный HDR-режим ТВ. Android 8.0+. Публичная бета.

**EN.** File analysis depends on server support; format badges are not confirmation of TV HDR output. Android 8.0+. Public beta.

## 1.64 / TV 0.28 — предыдущая публичная версия / previous public release

**RU.** На главном экране обновлён подзаголовок: Torrent Stream Manager.

**EN.** Updated the home screen subtitle: Torrent Stream Manager.

## 1.63 / TV 0.28 — previous version / предыдущая версия

### Русский
- Восстановлено прежнее расположение версий клиента и сервера; подзаголовок рядом с названием приложения.
- Общая матрица и матрица торрента доступны независимо от диагностики.
- Обновлены обнаружение сервера в локальной сети, работа с IP/портом, авторизация приставки, восстановление соединения и состояние пульта.
- Исправлены отдельные задержки команд проигрывателя, устаревшие состояния подключения и переходы при переименовании.
- Уменьшены лишние уведомления; Magnet и Torrent в одной строке; изменена логика обновления матриц и списков для уменьшения рывков.
- В ТВ-модуле 0.28 кнопка обновления приведена к общей стилистике. Добавлены отдельные обновления телефона и ТВ.

### English
- Restored the original client/server version layout and subtitle layout.
- Both overall and per-torrent matrices remain independent of diagnostics.
- Improved local server discovery, address handling, TV authorization, reconnect states and remote control.
- Addressed player command delays, stale connection state and rename navigation.
- Reduced redundant notices; compact magnet/torrent buttons; matrix/list updates adjusted to reduce layout jumps.
- TV 0.28 aligns update controls with the existing TV interface. Separate phone and TV updates.

## Initial development / Начальный этап

**Unreleased — 27 December 2026.** Added initial local engine connection and media-control tools.

**До первого релиза — 27 декабря 2026.** Добавлены начальная настройка подключения к локальному движку и управление просмотром.
