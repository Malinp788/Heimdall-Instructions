<p>
  <a href="https://github.com/Malinp788"><img src="assets/header.svg" alt="Heimdall v2, sentry-нода для Polygon Amoy" width="100%"></a>
</p>

# Установка Heimdall v2 (Amoy Sentry) для Polygon

Данное руководство описывает правильную последовательность установки Heimdall v2 для сети Amoy (Sentry Node), включая загрузку genesis-файла и snapshot.

---

## Шаг 1: Обновление и установка зависимостей
```bash
sudo apt -q update
sudo apt -qy install curl git jq lz4 build-essential wget pv screen
sudo apt -qy upgrade
```
---

## Шаг 2: Установка RabbitMQ (только для валидатора)
RabbitMQ использует bridge, который запускается на ноде валидатора. Для sentry-ноды этот шаг можно пропустить.
```bash
sudo apt install rabbitmq-server -y
sudo systemctl enable rabbitmq-server
sudo systemctl start rabbitmq-server
```
---

## Шаг 3: Установка Heimdall v2
Перед установкой проверьте [последний релиз](https://github.com/0xPolygon/heimdall-v2/releases) и подставьте его номер. На декабрь 2026 это v0.14.4.
```bash
HEIMDALL_VERSION="v0.14.4"
curl -L https://raw.githubusercontent.com/0xpolygon/install/heimdall-v2/heimdall-v2.sh | sudo bash -s -- "$HEIMDALL_VERSION" amoy sentry
```
Проверка установки:
```bash
heimdalld version
which heimdalld
```
---

## Шаг 4: Загрузка genesis файла
```bash
sudo mkdir -p /var/lib/heimdall/config
cd /var/lib/heimdall/config
sudo curl -fsSL https://storage.googleapis.com/amoy-heimdallv2-genesis/migrated_dump-genesis.json -o genesis.json
```
> Файл genesis.json должен быть на месте до распаковки snapshot и запуска Heimdall.

---

## Шаг 5: Установка rclone для загрузки snapshot
```bash
sudo apt install pv
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```
Создать конфиг `~/.config/rclone/rclone.conf`. Актуальные ключи для чтения возьмите на [странице снапшотов StakeCraft](https://services.stakecraft.com/docs/snapshots/polygon-snapshot): они могут меняться.
```bash
mkdir -p ~/.config/rclone/
cat <<EOF > ~/.config/rclone/rclone.conf
[r2]
type = s3
provider = Cloudflare
access_key_id = <ACCESS_KEY_ID>
secret_access_key = <SECRET_ACCESS_KEY>
acl = private
region = auto
endpoint = https://dd74dc687a5ce54107082a6849814c19.r2.cloudflarestorage.com
EOF
```
---

## Шаг 6: Загрузка snapshot Heimdall
Дату в имени файла замените на дату свежего снапшота. Список снапшотов: [StakeCraft](https://services.stakecraft.com/docs/snapshots/polygon-snapshot).
```bash
export RCLONE_REMOTE="r2"
export RCLONE_PATH="sc-snapshots/heimdall-amoy_<ГГГГ-ММ-ДД>.tar.gz"
export DEST_DIR="/var/lib/heimdall"
```
```bash
rclone cat "$RCLONE_REMOTE:$RCLONE_PATH" | pv | sudo tar -xz -C "$DEST_DIR"
```
Передать файлы пользователю `heimdall`, от имени которого работает сервис:
```bash
sudo chown -R heimdall /var/lib/heimdall
```
---

## Шаг 7: Настройка systemd-сервиса

Установщик из шага 3 уже создаёт сервис `heimdalld`. Проверьте его:
```bash
systemctl cat heimdalld
```
Если сервиса нет, создайте файл:
```bash
sudo nano /etc/systemd/system/heimdalld.service
```
Содержимое файла:
```ini
[Unit]
Description=heimdalld
StartLimitIntervalSec=500
StartLimitBurst=5

[Service]
User=heimdall
Type=simple
WorkingDirectory=/usr/bin
ExecStart=/usr/bin/heimdalld start --home /var/lib/heimdall --chain=amoy --rest-server
Restart=on-failure
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
> Чтобы сохранить файл в nano, нажмите `Ctrl+O` и `Enter`, затем `Ctrl+X` для выхода.

Включить автозапуск:
```bash
sudo systemctl daemon-reload
sudo systemctl enable heimdalld
```
---

## Шаг 8: Запуск сервиса Heimdall
```bash
sudo systemctl start heimdalld
sudo systemctl status heimdalld
```
Логи в реальном времени:
```bash
sudo journalctl -u heimdalld -f
```
---

## Шаг 9: Проверка синхронизации
```bash
curl -s localhost:26657/status | jq .result.sync_info
```
- `"catching_up": false`: нода синхронизирована
- `"latest_block_height"`: текущий блок ноды

---

После выполнения этих шагов Heimdall v2 установлен и работает в сети Amoy как sentry-нода.

---

Другие гайды и мои валидаторы: [профиль Monika](https://github.com/Malinp788)
