# Molecule
Добавьте несколько разных дистрибутивов (oraclelinux:8, ubuntu:latest) для инстансов и протестируйте роль, исправьте найденные ошибки, если они есть.
```yaml
platforms:
  - name: rockylinux10-vector-test
    image: geerlingguy/docker-rockylinux10-ansible
    pre_build_image: true
    privileged: true
    tmpfs:
      - /run
      - /tmp
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:ro
    cgroupns_mode: host
  - name: ubuntu22-vector-test
    image:  geerlingguy/docker-ubuntu2204-ansible
    pre_build_image: true
    privileged: true
    capabilities:
      - SYS_ADMIN
    tmpfs:
      - /run
      - /tmp
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:ro
```
Запуск:
```shell
molecule test
```
Вывод:  
![pic](/assets/img01.png)

Добавьте несколько assert в verify.yml-файл для проверки работоспособности vector-role (проверка, что конфиг валидный, проверка успешности запуска и др.).
```yaml
---
- name: Verify
  hosts: all
  gather_facts: false
  tasks:
    - name: 'Gather Local Users'
      ansible.builtin.getent:
        database: passwd
      become: true

    - name: 'Assert Vector User'
      ansible.builtin.assert:
        that:
          - "'vector' in getent_passwd"

    - name: 'Gather Vector Paths Stats'
      ansible.builtin.stat:
        path: "/usr/bin/vector"
      become: true
      register: vector_path

    - name: 'Assert Vector Paths Stats'
      ansible.builtin.assert:
        that:
          - "'vector' == vector_path.stat.pw_name"
          - "'vector' == vector_path.stat.gr_name"
          - "'0755' == vector_path.stat.mode"
          - vector_path.stat.exists

    - name: 'Gather Vector Config Files Stats'
      ansible.builtin.stat:
        path: "/etc/vector/vector.yaml"
      become: true
      register: vector_conf_path

    - name: 'Assert Vector Config Files Stats'
      ansible.builtin.assert:
        that:
          - "'vector' == vector_path.stat.pw_name"
          - "'vector' == vector_path.stat.gr_name"
          - vector_conf_path.stat.exists
```
Запуск:
```shell
molecule verify
```
Вывод:
![pic](/assets/img02.png)