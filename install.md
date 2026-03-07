# Установка Heimdall v2 (Amoy Sentry) для Polygon

Данное руководство описывает правильную последовательность установки Heimdall v2 для сети Amoy (Sentry Node), включая загрузку genesis-файла и snapshot.

---

## Шаг 1: Обновление и установка зависимостей

sudo apt -q update  
sudo apt -qy install curl git jq lz4 build-essential wget pv screen  
sudo apt -qy upgrade

---

## Шаг 2: Установка RabbitMQ

sudo apt install rabbitmq-server -y  
sudo systemctl enable rabbitmq-server  
sudo systemctl start rabbitmq-server

---

## Шаг 3: Установка Heimdall v2

curl -L https://raw.githubusercontent.com/0xpolygon/install/heimdall-v2/heimdall-v2.sh | sudo bash -s -- v0.6.0 amoy sentry  

Проверка установки:  
heimdalld version  
which heimdalld

---

## Шаг 4: Загрузка genesis файла

sudo mkdir -p /var/lib/heimdall/config  
cd /var/lib/heimdall/config  
curl -fsSL https://storage.googleapis.com/amoy-heimdallv2-genesis/migrated_dump-genesis.json -o genesis.json

> Файл genesis.json должен быть на месте до распаковки snapshot и запуска Heimdall.

---

## Шаг 5: Установка rclone для загрузки snapshot

sudo -v ; curl https://rclone.org/install.sh | sudo bash  
mkdir -p ~/.config/rclone/

Создать конфиг ~/.config/rclone/rclone.conf:

[r2]  
type = s3  
provider = Cloudflare  
access_key_id = <ACCESS_KEY>  
secret_access_key = <SECRET_KEY>  
acl = private  
region = auto  
endpoint = https://<ACCOUNT_ID>.r2.cloudflarestorage.com

---

## Шаг 6: Загрузка snapshot Heimdall

export RCLONE_REMOTE="r2"  
export RCLONE_PATH="sc-snapshots/heimdall-amoy_2026-03-07.tar.gz"  
export DEST_DIR="/var/lib/heimdall"  

sudo mkdir -p $DEST_DIR  
rclone cat "$RCLONE_REMOTE:$RCLONE_PATH" | pv | tar -xz -C "$DEST_DIR"

---

## Шаг 7: Настройка systemd сервиса для Heimdall

Создать файл /etc/systemd/system/heimdalld.service:

[Unit]  
Description=Heimdall Node  
After=network.target  

[Service]  
User=root  
ExecStart=/usr/bin/heimdalld start  
Restart=always  
RestartSec=5  
LimitNOFILE=65535  

[Install]  
WantedBy=multi-user.target

Активировать сервис:  
sudo systemctl daemon-reload  
sudo systemctl enable heimdalld

---

## Шаг 8: Запуск сервиса Heimdall

sudo systemctl start heimdalld  
sudo systemctl status heimdalld

---

## Шаг 9: Проверка синхронизации

curl -s localhost:26657/status | jq .result.sync_info

- "catching_up": false → нода синхронизирована  
- "latest_block_height" → текущий блок ноды

---

После выполнения этих шагов Heimdall v2 полностью установлен и готов к работе с сетью Amoy Sentry.