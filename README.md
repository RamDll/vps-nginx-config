# vps-nginx-config

Конфиг nginx для проксирования панели [ovpn-admin-hardened](https://github.com/RamDll/ovpn-admin-hardened) и [Grafana](https://github.com/RamDll/openvpn-monitoring) через HTTPS с Basic Auth.

## Что делает

- `/` → проксирует на панель ovpn-admin (`127.0.0.1:8080`)
- `/grafana/` → проксирует на Grafana (`127.0.0.1:3000`)
- HTTP (порт 80) редиректит на HTTPS, кроме пути `/.well-known/acme-challenge/` (нужен для выпуска Let's Encrypt IP-сертификата через acme.sh)
- Basic Auth защищает оба location через `/etc/nginx/.htpasswd`

## Установка

1. Замените `YOUR_SERVER_IP` на реальный публичный IP сервера:
```bash
   sed -i 's/YOUR_SERVER_IP/ВАШ_IP/g' ovpn-admin.conf
```

2. Скопируйте в nginx:
```bash
   cp ovpn-admin.conf /etc/nginx/sites-available/ovpn-admin
   ln -s /etc/nginx/sites-available/ovpn-admin /etc/nginx/sites-enabled/
   rm -f /etc/nginx/sites-enabled/default
```

3. Создайте пароль для Basic Auth:
```bash
   apt install apache2-utils -y
   htpasswd -c /etc/nginx/.htpasswd admin
```

4. Выпустите TLS-сертификат (см. [acme.sh](https://github.com/acmesh-official/acme.sh) с профилем `shortlived` для сертификата на голый IP) и укажите пути в `ssl_certificate`/`ssl_certificate_key`, либо используйте self-signed для теста.

5. Проверьте и перезапустите:
```bash
   nginx -t && systemctl reload nginx
```

## Требования

- Открыты порты 80/443 в firewall
- Панель ovpn-admin слушает на `127.0.0.1:8080`, Grafana — на `127.0.0.1:3000`
