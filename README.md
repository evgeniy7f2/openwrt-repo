# Домашний репозиторий пакетов OpenWrt (apk v3)

Раскладка GitHub Pages: индекс и пакеты лежат в `packages/x86_64/base/`.
После включения Pages репозиторий доступен по адресу:

    https://<логин>.github.io/<имя-репозитория>/packages/x86_64/base/packages.adb

## Подключение на роутере (OpenWrt 25.12)

```sh
echo 'https://<логин>.github.io/<имя-репозитория>/packages/x86_64/base/packages.adb' \
	> /etc/apk/repositories.d/customfeeds.list
scp -O root@<роутер>:/dev/null /dev/null   # (не нужно, ключ копится вручную)
# положить публичный ключ подписи индекса:
cat > /etc/apk/keys/sshc-repo.pem << 'EOF'
-----BEGIN PUBLIC KEY-----
...(содержимое sshc-repo.pem)...
-----END PUBLIC KEY-----
EOF
apk update
```

После этого `apk upgrade` больше не считает эти пакеты «no longer available from a
repository»: строка фидов — в `/etc/apk/repositories.d/customfeeds.list`
(`/etc/apk/repositories` в 25.12 не используется), ключ — в `/etc/apk/keys/`.

Предупреждение: если указанный репозиторий недоступен, apk 3.0.5 отказывается
что-либо ставить/обновлять, пока не добавишь `--force-missing-repositories`.

## Как собрано

- `.apk` собираются официальным OpenWrt SDK 25.12.6 на N100 (`tools/sdk-apk.ps1`).
- Индекс `packages.adb` строится там же: `make package/index` (формат v3, магик `ADBd`).
- Подпись — ключи SDK `private-key.pem` / `public-key.pem` (ECDSA P-256); публичный
  ключ лежит здесь как `sshc-repo.pem` и должен стоять в `/etc/apk/keys/` на роутере.
- Чужие пакеты (Flex-обвязка, файловый менеджер) добавлены в индекс их же файлами из
  `/opt/flex`, `/opt/file` роутера — они не пересобираются, а публикуются как есть.

## Обновление

`tools/publish-repo.ps1` пересобирает пакет, перегоняет всё в SDK, пересобирает
индекс, забирает `packages.adb` и ключ в эту папку, затем делает git commit/push.
