# Конфигурация виртуальной машины devops-vm

## 1. Параметры машины
- Память: 2048 МБ
- Процессоры: 2 ядра
- Диск: 25 ГБ (динамически расширяемый)
- ОС: Ubuntu Server 26.04
- Архитектура: x86_64

## 2. Сетевые интерфейсы
- Сетевой адаптер 1 (NAT): 10.0.2.15 (доступ в Интернет)
- Сетевой адаптер 2 (Host-only): 192.168.56.102
- Управление VM выполняется через Host-only сеть.

## 3. Подключение к серверу
- Пользователь: devops
- IP-адрес: 192.168.56.102
- SSH-порт: 22
- Приватный ключ: ~/.ssh/devops_vm

Команда подключения:
```bash
ssh -i ~/.ssh/devops_vm devops@192.168.56.102
```

## 4. Учётные записи
- student: системная учётная запись.
- devops: административная учётная запись, группа sudo.
- Для devops настроена SSH-аутентификация по ключу ed25519.
- Для devops настроен беспарольный sudo.

## 5. Служба SSH
- Порт: 22
- Файл конфигурации:
  /etc/ssh/sshd_config.d/00-ansible-hardening.conf

Основные директивы:
- PermitRootLogin no
- PasswordAuthentication no
- PubkeyAuthentication yes
- PermitEmptyPasswords no
- AllowUsers student devops
- X11Forwarding no

## 6. Правила межсетевого экрана UFW
Политики по умолчанию:
- Incoming: deny
- Outgoing: allow

Разрешённые порты:
- 22/tcp — SSH
- 80/tcp — HTTP

## 7. Автоматизация Ansible

Проект автоматизации расположен в каталоге ansible/.

Структура проекта:
- ansible.cfg — настройки Ansible.
- site.yml — основной playbook.
- requirements.yml — необходимые коллекции.
- inventory/bootstrap.ini — начальное подключение.
- inventory/prod.ini — рабочий inventory.
- group_vars/all.yml — общие переменные.
- roles/base — базовые пакеты и Docker.
- roles/ssh — пользователь, SSH и UFW.
- roles/nginx — установка и настройка Nginx.
- roles/app — развёртывание Docker-контейнера.
- verify.yml — проверка состояния сервера.

Используемые коллекции:
- ansible.posix
- community.docker
- community.general

Установка коллекций:
```bash
ansible-galaxy collection install -r requirements.yml
```

Проверка синтаксиса:
```bash
ansible-playbook site.yml --syntax-check
```

Первоначальное развёртывание:
```bash
ansible-playbook -i inventory/bootstrap.ini site.yml \
  --ask-pass --ask-become-pass \
  -e ansible_become_exe=/usr/bin/sudo.ws
```

Последующие запуски:
```bash
ansible-playbook site.yml \
  -e ansible_become_exe=/usr/bin/sudo.ws
```

Параметр ansible_become_exe используется как обходная мера
для особенностей sudo в данной виртуальной машине.

## 8. Docker и приложение

Docker Engine установлен и настроен на автоматический запуск.

Параметры приложения:
- Образ: ghcr.io/el1teharp521/devops-ci-app
- Версия (SHA): 61321d4c0da44c74756144771eed8c5dd19e18f5
- Имя контейнера: devops-ci-app
- Внутренний порт: 5000
- Порт приложения на VM: 5000

Проверка контейнера:
```bash
sudo docker ps
```

Проверка приложения напрямую:
```bash
curl http://127.0.0.1:5000/health
```

## 9. Nginx

Nginx используется как reverse proxy.

Конфигурация:
- /etc/nginx/sites-available/devops-ci-app
- /etc/nginx/sites-enabled/devops-ci-app

Входящий HTTP-трафик на порт 80 перенаправляется
на приложение 127.0.0.1:5000.

Проверка конфигурации:
```bash
sudo nginx -t
```

Проверка приложения через Nginx:
```bash
curl http://192.168.56.102/health
```

Ожидаемый ответ:
```json
{"status":"ok"}
```

## 10. Проверка конфигурации verify.yml

Для проверки состояния сервера используется отдельный
read-only playbook:

```bash
ansible-playbook verify.yml \
  -e ansible_become_exe=/usr/bin/sudo.ws
```

Проверяются:
- эффективные настройки SSH;
- состояние Docker-контейнера;
- доступность приложения;
- корректность health endpoint.

Успешный результат:
- failed=0
- unreachable=0
- changed=0

## 11. Проверка идемпотентности и восстановление Drift

Повторный запуск основного playbook позволяет проверить,
что сервер находится в требуемом состоянии.

```bash
ansible-playbook site.yml \
  -e ansible_become_exe=/usr/bin/sudo.ws
```

Для проверки восстановления выполнялись:
- удаление Docker-контейнера;
- изменение неправильного upstream-порта Nginx;
- повторное применение Ansible;
- восстановление приложения до HTTP 200 OK.

Также проверялась обработка несуществующего SHA образа.
При ошибке загрузки старый работающий контейнер сохранял
работоспособность.

## 12. Снимки состояния
- 01-clean-install — исходная чистая установка Ubuntu Server.
- 02-keys-configured — создание учётной записи devops
  и настройка входа по ключу.
- 03-ssh-hardened — настройка SSH и UFW.

## 13. Git
Проект размещён в GitHub.

Рабочая ветка: feature/ansible.
Pull Request #3 успешно объединён в main.

Для проверки состояния репозитория:
```bash
git status
git branch --show-current
```
