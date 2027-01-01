# Референсная реализация

Исполняемая спецификация находится в репозитории
[Lane Desktop](https://github.com/yuklinee/lane-desktop) (лицензия MIT). Ниже —
файлы, которые полезнее всего читать при портировании.

| Файл | Что показывает |
| --- | --- |
| [`pc/src/lane-bnit.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/src/lane-bnit.js) | BNIT: RC4*, канонизация query, HMAC-подпись, шифрование токена, base64, расшифровка red-ответов |
| [`pc/src/lane-client.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/src/lane-client.js) | HTTP-заголовки, подпись запроса, обработка `X-Core-Red` и `X-Core-Compressed` |
| [`pc/src/lane-audio.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/src/lane-audio.js) | Разбор delivery, RSA-OAEP, KDF по `LNSW`, AES-CTR для чанков, сборка MP3/M4A/Ogg |
| [`pc/main/lane-service.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/main/lane-service.js) | Сессия, refresh, poll входа, вызовы API, кэши и загрузка потока |
| [`pc/test/bnit.test.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/test/bnit.test.js) | Golden vectors подписи и round-trip тесты |
| [`pc/test/audio.test.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/test/audio.test.js) | Синтетические MP3/M4A/Ogg, KDF и проверка хвоста |
| [`pc/test/service.test.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/test/service.test.js) | Разбор delivery, allowlist медиа-хостов, фильтрация профиля, нормализация текстов |

Эти ссылки ведут в `main`; для стабильной версии используйте тег `v0.4.0`.
Код на JavaScript рассчитан на чтение как эталон: перенос на Rust, C#, Kotlin,
Swift или Python требует собственной проверки на контрольных векторах.

Если вы копируете код из `lane-desktop`, сохраните уведомление MIT и не включайте
в лицензию материалы Lane. Исходники Android-приложения в референсную реализацию
не входят.
