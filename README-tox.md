# Tox
Тестирование проводилось для 2 сред:  
`env_list = py39-ansible215, py39-ansible6`  
так как в задании указаны глубоко устаревшие версии

Подготовка окружения для запуска:

```bash
docker run --privileged=True --rm -v $PWD:/opt/vector-role -w /opt/vector-role -it ubuntu:24.04 /bin/bash
# inside container
apt update
apt install python3 tox python3-pip python3.12-venv
python3 -m venv .venv
source .venv/bin/activate
pip3 install tox
apt install software-properties-common -y
add-apt-repository ppa:deadsnakes/ppa
apt install python3.9 python3.9-venv python3.9-dev -y
apt install python3-setuptools-whl python3-pip-whl
python -m pip install --upgrade pip setuptools wheel
apt install podman
```

Вывод:
![pic](/assets/img03.png)