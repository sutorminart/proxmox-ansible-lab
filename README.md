# Proxmox Infrastructure as Code (Ansible)

Этот репозиторий содержит набор Ansible playbooks для автоматизации управления домашней лабораторией на базе **Proxmox VE 8**.

Проект решает задачу автоматического создания "Золотого образа" (Cloud-Init template) и быстрого развертывания виртуальных машин с предустановленным софтом.

## Технологический стек
* **Hypervisor:** Proxmox VE 8.4 (обновлен с версии 7.4)
* **Automation:** Ansible Core 2.14+
* **Modules:** community.proxmox
* **OS:** Ubuntu 24.04 LTS (Cloud Image)

## Возможности
1.  **setup_template.yml**:
    * Скачивает актуальный Cloud Image Ubuntu 24.04.
    * Настраивает "железо" (VirtIO, CPU Host pass-through, VGA).
    * Создает шаблон VM 9000 для дальнейшего клонирования.
2.  **deploy_vm.yml**:
    * Клонирует шаблон (Full clone).
    * Принудительно настраивает Cloud-Init (User, SSH Keys, Static IP) через `qm set` для обхода багов модуля.
    * Ожидает доступности SSH.
    * Устанавливает базовый набор утилит (`qemu-guest-agent`, `htop`, `git`, `curl`).

## Опыт миграции Proxmox 7 -> 8
В рамках подготовки инфраструктуры было произведено обновление гипервизора.
**Решенные проблемы:**
* Устранена ошибка "Fail" в `pve7to8` связанная с расхождением hostname/IP в `/etc/hosts`.
* Исправлены репозитории с `bullseye` на `bookworm` (Debian 12).
* Восстановлена работа Ansible (библиотека `proxmoxer`) через `pip break-system-packages` из-за политики PEP 668 в Debian 12.

## Запуск
1. Скопируйте пример инвентаря:
  	cp inventory.ini.example inventory.ini
2. Заполните api_token_secret и SSH ключи.
3. Запустите создание шаблона:
	ansible-playbook -i inventory.ini setup_template.yml
4. Разверните новую ВМ
	ansible-playbook -i inventory.ini deploy_vm.yml