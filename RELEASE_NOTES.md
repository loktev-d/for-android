## Stoyak для Android — клиент Stoat для stoat.zz.dvp.flant.dev

Форк [stoatchat/for-android](https://github.com/stoatchat/for-android) 2.0.2.

### Установка
Скачать `Stoyak.apk`, открыть и разрешить установку из этого источника. Ставится рядом с официальным Stoat (пакет `dev.flant.zz.stoyak`).

Обновления: вручную (новый APK поверх старого) или через [Obtainium](https://github.com/ImranR98/Obtainium) — добавить `https://github.com/loktev-d/for-android`.

### Отличия от апстрима
- **Наш сервер**: API, WebSocket, файлы (autumn), прокси (january) и ссылки — на `stoat.zz.dvp.flant.dev`.
- **Ссылки** `https://stoat.zz.dvp.flant.dev/...` (каналы, приглашения) открываются в приложении. Ссылки `stoat.chat`/`stt.gg`/`rvlt.gg` — нет.
- **Без запросов к revolt.chat**: отключены проверка статуса (health) и гео-запрос (возрастные ограничения для официального сервера).
- **Без Sentry**.
- **Своё имя** — Stoyak, своя подпись.

### Ограничения
- **Push-уведомлений пока нет** (нужен свой проект Firebase). Уведомления приходят, только пока приложение запущено.
- GIF-поиск работает через публичный gifbox.me, как в апстриме.
