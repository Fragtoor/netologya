# Домашнее задание к занятию "`Docker. Часть 2`" - `Сивков Александр`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
---

### Задание 1

`Docker Compose нужен для описания и запуска многоконтейнерных приложений с помощью одного YAML-файла, в котором сразу задаются все сервисы, сети, и переменные окружения. Лично мне он сильно упрощает учёбу и разработку: вместо того чтобы каждый раз вручную запускать и связывать контейнеры длинными командами, я могу одной командой поднять сразу всю нужную связку: бэкенд, бд и другое - а также легко хранить конфигурацию на гите и быстро разворачивать свои проекты на сервере.`

---

### Задание 2

```yaml
version: "3.8"
services: {}
volumes: {}
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16
```

---

### Задание 3

```yaml
version: "3.8"
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw
volumes:
  prometheus-data:
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16
```

---

### Задание 4

```yaml
version: "3.8"
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw

  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16

```

---

### Задание 5

```yaml
version: "3.8"
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw

  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw

  grafana:
    image: grafana/grafana:latest
    container_name: sivkov-av-netologya-grafana
    restart: unless-stopped
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - ./configs/grafana:/etc/grafana
      - grafana-data:/var/lib/grafana
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
  grafana-data:

networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16


```

---

### Задание 6


```yaml
version: "3.8"

services:
  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw
      
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw
      
  grafana:
    image: grafana/grafana:latest
    container_name: sivkov-av-netologya-grafana
    restart: unless-stopped
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - ./configs/grafana:/etc/grafana
      - grafana-data:/var/lib/grafana
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
  grafana-data:
  
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16
```

`Запуск в detached - режиме: `
```bash
docker compose up -d
```

---

### Задание 7

`1) docker-compose.yaml`
```yaml
version: "3.8"

services:
  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw
      
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw
      
  grafana:
    image: grafana/grafana:latest
    container_name: sivkov-av-netologya-grafana
    restart: unless-stopped
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - ./configs/grafana:/etc/grafana
      - grafana-data:/var/lib/grafana
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
  grafana-data:
  
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16
```

2) ![Скриншот команды docker ps после запуске docker-compose.yml](./img/dz/1.png)

3) ![Скриншот графика, построенного на основе метрики](./img/dz/2.png)

---

### Задание 4

`Приведите ответ в свободной форме........`

1. `Заполните здесь этапы выполнения, если требуется ....`
2. `Заполните здесь этапы выполнения, если требуется ....`
3. `Заполните здесь этапы выполнения, если требуется ....`
4. `Заполните здесь этапы выполнения, если требуется ....`
5. `Заполните здесь этапы выполнения, если требуется ....`
6. 

```
Поле для вставки кода...
version: "3.8"
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw

  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16

```

`При необходимости прикрепитe сюда скриншоты
![Название скриншота](ссылка на скриншот)`


### Задание 4

`Приведите ответ в свободной форме........`

1. `Заполните здесь этапы выполнения, если требуется ....`
2. `Заполните здесь этапы выполнения, если требуется ....`
3. `Заполните здесь этапы выполнения, если требуется ....`
4. `Заполните здесь этапы выполнения, если требуется ....`
5. `Заполните здесь этапы выполнения, если требуется ....`
6. 

```
Поле для вставки кода...
version: "3.8"
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw

  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16

```

`При необходимости прикрепитe сюда скриншоты
![Название скриншота](ссылка на скриншот)`


### Задание 4

`Приведите ответ в свободной форме........`

1. `Заполните здесь этапы выполнения, если требуется ....`
2. `Заполните здесь этапы выполнения, если требуется ....`
3. `Заполните здесь этапы выполнения, если требуется ....`
4. `Заполните здесь этапы выполнения, если требуется ....`
5. `Заполните здесь этапы выполнения, если требуется ....`
6. 

```
Поле для вставки кода...
version: "3.8"
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: sivkov-av-netology-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - configs/prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    networks:
      - sivkov-av-my-netology-hw

  pushgateway:
    image: prom/pushgateway:latest
    container_name: sivkov-av-netology-pushgateway
    restart: unless-stopped
    ports:
      - "9091:9091"
    networks:
      - sivkov-av-my-netology-hw
      
volumes:
  prometheus-data:
networks:
  sivkov-av-my-netology-hw:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.5.0.0/16

```

`При необходимости прикрепитe сюда скриншоты
![Название скриншота](ссылка на скриншот)`

