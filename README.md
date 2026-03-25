# Nginx Ansible Role

Роль для установки, настройки и удаления Nginx.

---

## Что делает роль

* Устанавливает Nginx из официального репозитория
* Создаёт конфиг `/etc/nginx/nginx.conf`
* Перезапускает или перезагружает сервис
* Может удалить Nginx

Поддерживаются:

* Ubuntu / Debian
* CentOS / RHEL / Rocky / Alma

---

## Переменные

```yaml
nginx_user: root
nginx_version: 1.26.3
```

---

## Пример использования

```yaml
- hosts: servers
  become: true

  roles:
    - role: nginx-role
      vars:
        nginx_user: www-data
        nginx_version: 1.26.3
```

---

## Теги

Можно запускать отдельные части роли:

```bash
# Установка
--tags nginx_install

# Настройка
--tags nginx_config

# Удаление
--tags nginx_remove
```

---

## Примеры запуска

```bash
ansible-playbook playbook.yml --tags nginx_install
ansible-playbook playbook.yml --tags nginx_config
ansible-playbook playbook.yml --tags nginx_remove
```

---

## Тест

```bash
cd nginx/tests
ansible-playbook -i inventory test.yml
```

---

## Автор

Patylitsin Alexander
