## Установщик 1С

Zstandard-архив установщика хранится через Git LFS в файлах
`source/vendor/onec/setup-full-8.5.1.1522-x86_64.run.zst.part000` ...
`part024`. Если после клонирования вместо частей остались файлы-указатели,
выполните `git lfs pull`. Dockerfile соединяет части и проверяет SHA-256
распакованного установщика перед запуском.

## Первый запуск

Организатор до передачи доступа участникам кладёт в
`license-input/developer-credentials.txt` ровно две строки: логин
`developer.1c.ru` и пароль. 

```bash
chmod 700 license-input
chmod 600 license-input/developer-credentials.txt
sha256sum -c SHA256SUMS
docker compose up -d --build --wait --wait-timeout 1200
```

Если первая активация не удалась, положите исправленный файл и выполните:

```bash
docker compose restart onec
docker compose up -d --no-build --wait --wait-timeout 1200
```
