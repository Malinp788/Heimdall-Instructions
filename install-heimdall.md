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

## Шаг 2: Установка RabbitMQ
```bash
sudo apt install rabbitmq-server -y  
sudo systemctl enable rabbitmq-server  
sudo systemctl start rabbitmq-server
```
---

## Шаг 3: Установка Heimdall v2
```bash
curl -L https://raw.githubusercontent.com/0xpolygon/install/heimdall-v2/heimdall-v2.sh | sudo bash -s -- v0.6.0 amoy sentry  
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
curl -fsSL https://storage.googleapis.com/amoy-heimdallv2-genesis/migrated_dump-genesis.json -o genesis.json
```
> Файл genesis.json должен быть на месте до распаковки snapshot и запуска Heimdall.

---

## Шаг 5: Установка rclone для загрузки snapshot
```bash
sudo apt install pv
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```
Создать конфиг ~/.config/rclone/rclone.conf:
```bash
cd ~/
mkdir -p ~/.config/rclone/
cat <<EOF > ~/.config/rclone/rclone.conf
[r2]
type = s3
provider = Cloudflare
access_key_id = 849df1cd0e8666858df4b1e182a4b2cd
secret_access_key = 568a53f5d4ca2b3d38780cd3e7a11ce2d6fe2887fbbe04405a96fc77021e917c
acl = private
region = auto
endpoint = https://dd74dc687a5ce54107082a6849814c19.r2.cloudflarestorage.com
EOF
```
---

## Шаг 6: Применить переменные окружения и загрузить snapshot Heimdall
```bash
export RCLONE_REMOTE="r2"  
export RCLONE_PATH="sc-snapshots/heimdall-amoy_2026-03-07.tar.gz"  
export DEST_DIR="/var/lib/heimdall"  
```
```bash
rclone cat "$RCLONE_REMOTE:$RCLONE_PATH" | pv | tar -xz -C "$DEST_DIR"
```
> Список актуальных snapshot https://services.stakecraft.com/docs/snapshots/polygon-snapshot.```
---

## Шаг 7: Настройка systemd сервиса для Heimdall

Создать файл:
```bash
nano /etc/systemd/system/heimdalld.service:
```
```bash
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
```
> Для сохранения нажимаем комбинацию клавиш Ctrl + A + D, подтверждаем "y".

Активировать сервис:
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
---

## Шаг 9: Проверка синхронизации
```bash  
curl -s localhost:26657/status | jq .result.sync_info
---
- "catching_up": false → нода синхронизирована  
- "latest_block_height" → текущий блок ноды

---


После выполнения этих шагов Heimdall v2 полностью установлен и готов к работе с сетью Amoy Sentry.




