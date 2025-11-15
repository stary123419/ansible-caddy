Ansible Role: Caddy with L4 Proxy

https://img.shields.io/badge/License-MIT-yellow.svg
https://img.shields.io/badge/role-caddy__l4--proxy-blue

Ansible роль для установки и настройки Caddy сервера с поддержкой L4 прокси. Роль предоставляет гибкую конфигурацию для работы как с HTTP/HTTPS реверс-прокси, так и с TCP/UDP L4 проксированием.
🚀 Особенности

    Установка Caddy сервера из официальных репозиториев

    Поддержка L4 прокси через плагин caddy-l4

    Гибкая система конфигурации через переменные

    Поддержка IP-based фильтрации доступа

    Конфигурация через Jinja2 шаблоны

    Автоматическая перезагрузка сервиса при изменении конфигурации

📁 Структура роли
```text
.
├── defaults
│   └── main.yml          # Переменные по умолчанию
├── handlers
│   └── main.yml          # Обработчики сервиса
├── tasks
│   ├── l4-proxy.yml      # Задачи для L4 прокси
│   └── main.yml          # Основные задачи
└── templates
    └── Caddyfile.j2      # Шаблон конфигурации
```
📋 Требования

    Ansible 2.9+

    Ubuntu/Debian хосты

    Привилегии root/sudo

⚙️ Установка

Добавьте роль в ваш requirements.yml:
```yaml

- src: https://github.com/your_username/ansible-role-caddy-l4-proxy
  name: caddy_l4_proxy
```
🔧 Использование
Базовая настройка:
```yaml

- hosts: servers
  roles:
    - role: caddy_l4_proxy
      vars:
        caddy_l4_proxy_enabled: true
        caddy_config:
          - domain: "example.com"
            upstream: "http://localhost:3000"
          - domain: "api.example.com"
            upstream: "http://localhost:3001"
```
Пример с L4 прокси:
```yaml
- hosts: servers
  roles:
    - role: caddy_l4_proxy
      vars:
        caddy_l4_proxy_enabled: true
        caddy_config:
          - domain: "ssh.example.com:2222"
            caddy_l4_proxy: true
            caddy_trusted_ips:
              - "192.168.1.0/24"
              - "10.0.0.1/32"
            upstream: "localhost:22"
          - domain: "https.example.com"
            upstream: "http://localhost:8080"
            caddy_trusted_ips:
              - "0.0.0.0/0"
```
📊 Переменные

Основные переменные:
```
Переменная	            По умолчанию	          Описание
caddy_l4_proxy_enabled	    false	    Включить поддержку L4 прокси
caddy_trusted_ips	    ["0.0.0.0/0"]	Список доверенных IP/CIDR
caddy_path	        /usr/bin/caddy	    Путь к бинарнику Caddy
caddy_l4_binary_url	    [ссылка]	    URL для скачивания Caddy с L4 плагином
```
### Конфигурация сервисов:

Массив caddy_config поддерживает следующие параметры для каждого сервиса:
```
Параметр	    Обязательный	    Описание
domain	            Да	Домен или адрес для проксирования
upstream	        Да	Целевой сервер для проксирования
caddy_l4_proxy	    Нет	Использовать L4 прокси (true/false)
caddy_trusted_ips	Нет	Список доверенных IP для этого сервиса
caddy_public_paths	Нет	Публичные пути для HTTP прокси
```
🔒 Безопасность
Ограничение доступа по IP:
```yaml
caddy_config:
  - domain: "admin.example.com"
    upstream: "http://localhost:3000"
    caddy_trusted_ips:
      - "192.168.1.0/24"
      - "10.0.0.100/32"
```
L4 прокси с аутентификацией:
```yaml
caddy_config:
  - domain: "database.example.com:5432"
    caddy_l4_proxy: true
    caddy_trusted_ips:
      - "10.0.0.0/8"
    upstream: "localhost:5432"
```
🛠️ Примеры конфигураций

Веб-приложение с защитой админки:
```yaml
caddy_config:
  - domain: "app.example.com"
    upstream: "http://localhost:3000"
  - domain: "app.example.com"
    caddy_public_paths:
      - "/api/public/*"
      - "/static/*"
    caddy_trusted_ips:
      - "192.168.1.0/24"
    upstream: "http://localhost:3000"
```
Смешанная конфигурация (HTTP + L4):
```yaml
caddy_l4_proxy_enabled: true
caddy_config:
  - domain: "web.example.com"
    upstream: "http://localhost:8080"
  - domain: "ssh.example.com:2222"
    caddy_l4_proxy: true
    upstream: "localhost:22"
  - domain: "db.example.com:5432"
    caddy_l4_proxy: true
    caddy_trusted_ips:
      - "10.0.0.0/8"
    upstream: "localhost:5432"
```
🔄 Обработчики

Роль включает обработчик для автоматической перезагрузки Caddy при изменении конфигурации:
```yaml
- name: restart caddy
  systemd:
    name: caddy
    state: restarted
    daemon_reload: true
```
🐛 Устранение неполадок

Проверка конфигурации:
```bash
sudo caddy validate --config /etc/caddy/Caddyfile
```
Статус сервиса:
```bash
sudo systemctl status caddy
```
Логи:
```bash
sudo journalctl -u caddy -f
```
📝 Лицензия

MIT
🤝 Вклад
```
Примечание: Для работы L4 прокси требуется специальная сборка Caddy с плагином caddy-l4. Роль автоматически загружает совместимую версию при включении caddy_l4_proxy_enabled.
```