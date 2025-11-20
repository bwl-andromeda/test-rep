# Начало работы

Для запуска данного playbook необходимо создать 3 debian подобные ноды и заполнить hosts.ini для группы haproxy и прокинуть ssh ключ на все ноды и создать отдельного пользователя с правами на группу sudo без пароля или можно было использовать ansible-vault.

Пример hosts.ini:
```ini
[haproxy]
192.168.186.31
192.168.186.17
192.168.186.213

[all:vars]
ansible_user=adminin
ansible_ssh_private_key_file=/home/torch/.ssh/id_rsa
```

## Проверка доступности

```bash
ansible -i hosts.ini haproxy -m ping
```

## Запуск playbook

```bash
ansible-playbook -i hosts.ini playbook.yml
```