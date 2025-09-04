# Ansible module
**Шаг 1.** В виртуальном окружении создайте новый `my_own_module.py` файл  
**Шаг 2.** Наполните его содержимым  
**Шаг 3.** Заполните файл в соответствии с требованиями Ansible так, чтобы он выполнял основную задачу: module должен создавать текстовый файл на удалённом хосте по пути, определённом в параметре `path`, с содержимым, определённым в параметре `content`  
См. [my_own_module.py](my_own_module.py)  
**Шаг 4.** Проверьте module на исполняемость локально  
![pic](/assets/img_1.png)  
**Шаг 5.** Напишите single task playbook и используйте module в нём  
```yaml
---
- name: Module test
  hosts: localhost
  tasks:

  - name: Create file with context
    yakov_m.yandex_cloud_elk.my_own_module:
      path: './try.txt'
      content: "It works"
```
**Шаг 6.** Проверьте через playbook на идемпотентность
![pic](/assets/img_2.png) 
**Шаг 7.** Выйдите из виртуального окружения  
**Шаг 8.** Инициализируйте новую collection: `ansible-galaxy collection init my_own_namespace.yandex_cloud_elk`  
**Шаг 9.** В эту collection перенесите свой module в соответствующую директорию  
**Шаг 10.** Single task playbook преобразуйте в single task role и перенесите в collection. У role должны быть default всех параметров module
**Шаг 11.** Создайте playbook для использования этой role
```yaml
---
  - name: Create file with context
    hosts: localhost
    roles:
      - yakov_m.yandex_cloud_elk.write_file
    vars:
      path: './try.txt'
      content: "It works!"
```
**Шаг 12.** Заполните всю документацию по collection, выложите в свой репозиторий, поставьте тег `1.0.0` на этот коммит  
**Шаг 13.** Создайте .tar.gz этой collection: `ansible-galaxy collection build` в корневой директории collection  
**Шаг 14.** Создайте ещё одну директорию любого наименования, перенесите туда single task playbook и архив c collection  
**Шаг 15.** Установите collection из локального архива: `ansible-galaxy collection install <archivename>.tar.gz`  
![pic](/assets/img_3.png)
**Шаг 16.** Запустите playbook, убедитесь, что он работает  
![pic](/assets/img_4.png)
**Шаг 17.** В ответ необходимо прислать ссылки на collection и tar.gz архив, а также скриншоты выполнения пунктов 4, 6, 15 и 16  
