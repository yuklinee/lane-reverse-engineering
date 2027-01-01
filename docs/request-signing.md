# Подпись запросов BNIT

Все запросы к API проходят через нативный механизм, который в исследовании
называется **BNIT**. Это не стандартный OAuth и не стандартная подпись AWS.
Для взаимодействия с API нужно повторять её на своей платформе.

Референсная реализация: [`pc/src/lane-bnit.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/src/lane-bnit.js)
и [`pc/src/lane-client.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/src/lane-client.js).
Ниже — описание формата, достаточное для переноса.

## Константы

В исследованной версии 1.5 (build 405):

- Ключ подписи — 32 ASCII-байта: `SqperSzvbntKmv_CbnngeThis_12303!`.
- Алфавит custom base64 (64 символа):
  `zxcvbnmasdfghjklqwertyuiop1234567890-_QWERTYUIOPASDFGHJKLZXCVBNM`.
- `inode` по умолчанию в референсной реализации — `656421`; в профиле
  сохраняется своё числовое значение.
- `X-App-Version: 1.5`, `X-App-Build: 405`, `X-Platform: android`,
  `X-Device-Platform: android`, `User-Agent: okhttp/4.12.0`.

Ключ — встроенная в приложение константа совместимости, а не пользовательский
секрет. Не путайте её с токеном аккаунта.

## Заголовки

Подписанный запрос содержит как минимум:

| Заголовок | Назначение |
| --- | --- |
| `X-Core-Token` | custom base64 от `key2 || tokenCipher(key2, plain)` |
| `X-Request-Trace-Id` | UUID, собранный из случайных слов |
| `X-Client-Meta` | custom base64 от 24 случайных байт |
| `LDI` | стабильный идентификатор устройства |
| `Accept-Language`, `TZ` | язык и часовой пояс |
| `Authorization` | `Bearer <access-token>` для защищённых методов |
| `X-Accept-Red` | `1`, если клиент умеет принимать red-ответы |

Для потоков дополнительно используются `X-Lane-Playback-Public-Key` и
`X-Lane-CDN-Delivery` (см. [api.md](api.md#потоки-аудио)).

## Канонизация query

Перед подписью query приводится к виду:

1. Разбить по `&`, декодировать percent-encoding (`+` → пробел) в ключах и
   значениях.
2. При повторе имени оставить **первое** значение.
3. Отсортировать пары по байтам ключа (UTF-8).
4. Склеить как `key=value` через `&`, не добавляя обратное percent-encoding.

Примеры из тестов:

```text
prefetch=0                                         -> prefetch=0
trackId=A&refId=B&streamQuality=C                  -> refId=B&streamQuality=C&trackId=A
q=test%20drive&q=ignored                           -> q=test drive
q=%D0%B3%D0%BE%D0%BB                                   -> q=гол
b=2&a=1&a=3                                       -> a=1&b=2
```

В HTTP-запросе отправляется исходная строка query, а в подпись попадает
канонизированная. Сервер, по всей видимости, канонизирует её сам; расхождение
канонизации — типичная причина `INVALID_SIGNATURE`.

## Генерация запроса

Пусть:

- `method` — `GET`, `POST`, `DELETE` и т. п.;
- `path` — путь без query, начиная с `/`;
- `query` — канонизированная query без `?`;
- `body` — открытые байты тела (для GET — пустые);
- `ts` — `Date.now() + offset` в миллисекундах, строка;
- `KEY` — ключ из раздела «Константы»;
- `boot` — UUID экземпляра приложения, `inode` — строка.

### 1. Случайные слова

Сгенерировать 15 беззнаковых 32-битных слов `rnd[0..14]` (60 случайных байт,
разбитых как little-endian). В тестах используется фиксированная
последовательность, чтобы результат был воспроизводимым.

### 2. Nonce и тело

```text
nonce = LE32(rnd[0]) || LE32(rnd[1]) || LE32(rnd[2]) || LE32(rnd[3])   // 16 байт
nonceHex = hex(nonce)
payload = RC4_mut(KEY || ascii(nonceHex) || ascii(ts), body)
```

`RC4_mut` — изменённый RC4:

```text
инициализация S-box и KSA — как в RC4 с ключом KEY || ...
для каждого байта d:
  i = (i + 1) & 0xff
  j = (j + S[i]) & 0xff
  swap(S[i], S[j])
  k = S[(S[i] + S[j]) & 0xff]
  out = k XOR d
  idx = (k + i) & 0xff
  S[idx] = (S[idx] + k) & 0xff
```

Именно `payload` отправляется как тело, если `body` непустое. Заголовок
`Content-Type` при этом — `application/json; charset=UTF-8`.

### 3. Подпись

```text
msg1 = ascii(method + ":" + path + ":" + query + ":" + ts + ":" + nonceHex + ":")
       || payload
       || ascii(":" + boot + ":" + inode)

digest = HMAC-SHA256(KEY, msg1)          // 32 байта
plain = ascii(hex(digest) + "|" + ts + "|" + nonceHex + "|" + boot + "|" + inode
              + "|" + (body.length > 0 ? "1" : "0"))
```

`body.length` — длина **открытого** тела, даже если отправляется `payload`.

### 4. Шифрование токена

`key2` — четыре байта `rnd[4]` в **big-endian** (единственное место с
big-endian в этой части; будьте внимательны).

```text
tokenCipher(key2, plain):
  S = identity(256)
  j = 0
  for i in 0..255:
    j = (j + S[i] + KEY[i mod 32] + key2[i mod len(key2)]) & 0xff
    swap(S[i], S[j])
  i = 0; j = 0; carry = 0x5a
  for each d in plain:
    i = (i + 1) & 0xff
    j = (j + S[i]) & 0xff
    swap(S[i], S[j])
    idx = ((S[i] + S[j]) & 0xff) XOR carry
    v = S[idx] XOR d
    v = rotl8(v, 3)
    carry = (carry + v) & 0xff
    out.push(carry)
```

`rotl8(v, 3) = ((v << 3) | (v >> 5)) & 0xff`.

```text
blob = key2 || tokenCipher(key2, plain)
X-Core-Token = customBase64(blob)
```

`customBase64` использует алфавит из раздела «Константы»; недостающие символы
дополняются точкой `.`. Декодер игнорирует `.` и `=`. Это **не** стандартный
base64: использовать обычный `btoa`/`Buffer.from(..., 'base64')` нельзя.

### 5. Trace ID и Client Meta

- `traceId` — 4 UUID-группы из `rnd[5..8]`: каждое 32-битное слово
  сериализуется в 8 hex-символов little-endian, затем строка режется в формате
  `8-4-4-4-12`.
- `clientMeta` — 24 байта из `rnd[9..14]`, каждое слово little-endian, затем
  `customBase64`.

## Полный пример

Входы golden vector из тестов:

```text
method = ARG_A
path   = ARG_B
query  = ARG_C
body   = [01 02 03 04]
nowMs  = 1700000000123
bootId = 0123abcd-1111-2222-3333-444455556666
inode  = 4660
rnd    = 01020304 05060708 090a0b0c 0d0e0f10 11121314
         15161718 191a1b1c 1d1e1f20 21222324 25262728
         292a2b2c 2d2e2f30 31323334 35363738 393a3b3c
```

Ожидаемые значения:

```text
X-Request-Trace-Id = 18171615-1c1b-1a19-201f-1e1d24232221
X-Client-Meta      = fc3QdeAYf9-AgDLIjvhDhr7Kj0tVkFEZ
payload            = ce ca bb 93
X-Core-Token       = bwsrnd7LJ9TcQkA7umSJWKQh5bKrtWhW5FqLkf_O9nRwBCz...
```

Полная строка `X-Core-Token` и вариант длинного тела приведены в
[`pc/test/bnit.test.js`](https://github.com/yuklinee/lane-desktop/blob/main/pc/test/bnit.test.js).
Скопируйте контрольный вектор в свой порт и сравните все промежуточные значения.

## Ответы `X-Core-Red`

Если ответ содержит `X-Core-Red: 1`:

1. Взять `X-Resp-Nonce` (ASCII).
2. Расшифровать тело как `RC4_mut(KEY || ascii(nonce), body)` — тем же
   вариантом RC4, что и для запроса.
3. Если `X-Core-Compressed: 1`, распаковать результат gzip (gunzip).
4. Если распаковка не удалась, оригинальный клиент оставляет сырые байты;
   повторное использование закэшированного ответа бессмысленно, поскольку nonce
   обычно уникален для ответа.

Кэширование HTTP-ответов с red-шифрованием нужно отключать (`cache: no-store`).

## Частые ошибки

- Подпись считается по **канонизированной** query, а не по исходной строке.
- `key2` пишется **big-endian**, nonce и остальные слова — little-endian.
- В `X-Core-Token` используется **сырой** HMAC-дайджест сначала как hex-строка
  внутри `plain`, а не как бинарный блок.
- В `X-Core-Token` входит `key2 || ciphertext`, а не только ciphertext.
- Пустое тело не отправляется; флаг последнего поля `plain` при этом `0`.
- Не путайте `X-Core-Token` (подпись запроса) с access-токеном в `Authorization`.
- TLS и `Authorization` не заменяют подпись: без BNIT-заголовков сервер ответит
  `MISSING_SIGNATURE_TOKEN` / `INVALID_SIGNATURE`.
- Значения `X-App-Version` и `X-App-Build` влияют на совместимость; при смене
  версии Android-приложения формат может измениться.

## Проверка

Минимальная стратегия — перенести тесты из референсной реализации: golden
vector с фиксированными случайными словами, канонизация query, round-trip
шифрования токена и red-ответа. Дополнительно сверяйте заголовки на живом
`GET /users/me`. Если сервер принял запрос, это ещё не доказывает корректность
всех полей: сверяйте байты с контрольным вектором.
