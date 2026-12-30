# Release notes / История версий

## 1.81 / TV 0.30 — актуальные версии / current releases

**RU.** В настройках телефона восстановлен единый переключатель автоматической проверки и загрузки обновлений, как на ТВ. Ручная проверка, подписанное OTA, исправления загрузки и все остальные функции сохранены. ТВ 0.30 без изменений.

**EN.** Restored a single automatic check-and-download toggle in phone settings, consistent with TV. Manual checking, signed OTA, download fixes and other functionality are unchanged. TV 0.30 is unchanged.

## 1.80 / TV 0.30 — заменена версией 1.81 / superseded by 1.81

**RU.** Повышена надёжность OTA: поддержка перенаправлений GitHub без привязки к пути CDN, ограниченные повторные запросы при временных ошибках, проверка и восстановление загрузки, понятные сообщения. Проверка при запуске и восстановлении сети учитывает настройки пользователя. На ТВ возвращён единый переключатель автоматической проверки и загрузки. Постоянные сертификаты и остальной функционал сохранены, установка только с подтверждением.

**Важно:** если старая версия не скачивает обновление, [установите Tivrenza 1.81](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-181/tivrenza-phone-production-181.apk) поверх имеющегося приложения. Для ТВ 0.28 используйте встроенный модуль 0.30 из новой версии телефона или [APK TV 0.30](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk). Не удаляйте приложение.

**EN.** More resilient OTA: GitHub CDN redirect handling, bounded retries for transient errors, verified download recovery and clearer error messages. Checks on launch and network recovery respect user settings. Restored a single check-and-download toggle on TV. Permanent signing certificates and existing functionality retained; installation requires confirmation.

**Important:** if an older app cannot download an update, [install Tivrenza 1.81](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-181/tivrenza-phone-production-181.apk) over the installed version. For TV 0.28, use the bundled 0.30 module or [TV 0.30 APK](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk). Do not uninstall.

## 1.78 / TV 0.28 — предыдущая публичная версия / previous public release

**RU.** Исправлена загрузка подписанного APK после изменения GitHub пути перенаправления. Оба поддерживаемых пути разрешены только на прежних доверенных HTTPS-хостах; контроль подписи, хеша, длины и идентификатора APK сохранён. Все возможности 1.77 без изменений.

> **Важно для пользователей более ранних версий.** Если встроенная загрузка обновления завершается ошибкой, [скачайте APK Tivrenza 1.78](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-178/tivrenza-phone-production-178.apk) и установите поверх старой версии, не удаляя приложение. Подпись сохранена. Исправлен путь загрузки GitHub для последующих OTA-обновлений.

**EN.** Fixed signed APK downloads after GitHub changed its asset redirect path. The current and legacy paths are accepted only on the existing trusted HTTPS hosts; signature, hash, length and APK identity verification remain unchanged. All 1.77 features preserved.

> **Important for older versions:** If the in-app update download fails, [download Tivrenza 1.78 APK](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-178/tivrenza-phone-production-178.apk) and install it over the existing app without uninstalling. The signing certificate is unchanged. The GitHub download path is corrected for future OTA updates.

## 1.77 / TV 0.28 — предыдущая публичная версия / previous public release

### Русский — изменения с 1.64

- Постер текущей раздачи на карточке плеера, если он доступен на TorrServer; кеширование изображений и поддержка HTTP/HTTPS. Без пустого места при отсутствии постера.
- Привязка метаданных к текущему воспроизведению, включая внешние плееры: точное совпадение названия или идентификатора без произвольного выбора другой раздачи.
- Компактные графические обозначения разрешения, видеокодеков, SDR, HDR10/HDR10+, Dolby Vision, HLG, 3D и других форматов из доступного описания; дополнительные сведения об озвучке и дорожках.
- Сиды, пиры, процент заполнения кеша и подробная информация по кнопке ⓘ. При поддержке сервером — однократный анализ выбранного файла по запросу, с сохранением результата.
- Более стабильная карточка воспроизведения: крупный постер, лаконичные строки, фиксированное место для времени окончания, единицы GB/MB и компактная прокручиваемая полоса значков.
- Добавление .torrent и Magnet через одну графическую кнопку с понятным меню. Оба действия и управление соединением сохранены.
- Сохранены управление TorrServer, профили, общая и индивидуальная матрицы, управление Android TV и действующая система обновлений. ТВ-модуль 0.28 без изменений.

### English — changes since 1.64

- Current torrent artwork on the playback card when available from TorrServer, cached and loaded via HTTP/HTTPS. No empty artwork placeholder.
- Safer metadata matching for external playback using a matching identity or unambiguous title.
- Compact graphic badges for explicit resolution, video codecs, SDR, HDR10/HDR10+, Dolby Vision, HLG, 3D and other available format tags; additional audio and track information.
- Seeders, peers, cache occupancy percentage and detailed information via ⓘ. On supported servers, one on-demand file analysis with a saved result.
- More stable playback layout, larger artwork, concise labels, reserved finish-time space, GB/MB units and a horizontally scrollable badge strip.
- One compact torrent/Magnet menu, preserving both original actions and connection controls.
- Existing TorrServer management, profiles, cache matrices, Android TV controls and update system preserved. TV companion 0.28 unchanged.

**RU.** Подписано прежним релизным сертификатом. Поддержка анализа зависит от сервера, значки не подтверждают активный HDR-режим ТВ. Android 8.0+. Публичная бета.

**EN.** Signed with the existing release certificate. File analysis depends on server support; format badges are not confirmation of TV HDR output. Android 8.0+. Public beta.

## 1.64 / TV 0.28 — предыдущая публичная версия / previous public release

**RU.** На главном экране единый подзаголовок Torrent Stream Manager; остальной функционал, положение элементов и ТВ-модуль 0.28 сохранены. Обе APK и файлы OTA подписаны постоянными сертификатами. Витрина и каналы обновлений открыты; загрузка обоих APK и проверка контрольных сумм и подписей OTA выполнены без авторизации.

**EN.** Unified the home screen subtitle with Torrent Stream Manager branding. Functionality, layout and TV module 0.28 are unchanged. Both APKs and OTA files are signed with their permanent keys. Public downloads and both OTA manifests were verified without authentication.

## 1.63 / TV 0.28 — previous version / предыдущая версия

### Русский
- Восстановлено прежнее расположение версий клиента и сервера; подзаголовок рядом с названием приложения.
- Общая матрица и матрица торрента доступны независимо от диагностики; сохранены данные и визуальные показатели.
- Обновлены обнаружение сервера в локальной сети, работа с IP/портом, авторизация приставки, восстановление соединения и состояние пульта.
- Исправлены отдельные задержки команд проигрывателя, устаревшие состояния подключения и переходы при переименовании.
- Уменьшены лишние уведомления; Magnet и Torrent в одной строке; изменена логика обновления матриц и списков для уменьшения рывков.
- В ТВ-модуле 0.28 кнопка обновления приведена к общей стилистике. Предусмотрены отдельные подписанные обновления телефона и ТВ.
- APK подписаны постоянными сертификатами; проверка на реальных устройствах продолжается. Публичный выпуск ещё не открыт.

### English
- Restored the original client/server version layout and subtitle layout.
- Both overall and per-torrent matrices remain independent of diagnostics.
- Improved local server discovery, address handling, TV authorization, reconnect states and remote control.
- Addressed player command delays, stale connection state and rename navigation.
- Reduced redundant notices; compact magnet/torrent buttons; matrix/list updates adjusted to reduce layout jumps.
- TV 0.28 aligns update controls with the existing TV interface. Phone and TV use separately signed update manifests.
- APK signatures verified; physical device acceptance continues. No public release yet.

## Previous development notes

**Unreleased — 27 December 2026.** Tivrenza is being developed as a standalone graphical management interface for streaming engines. Initial local engine connection and limited media-control paths exist in engineering builds; no public binary, device compatibility list or store release is available.

**До первого релиза — 27 декабря 2026.** Tivrenza разрабатывается как самостоятельный графический интерфейс управления стриминговыми движками. В инженерных сборках реализованы начальная настройка подключения к локальному движку и проверяемые сценарии управления просмотром. Публичных APK, подтверждённого списка устройств и релиза в магазинах пока нет.
