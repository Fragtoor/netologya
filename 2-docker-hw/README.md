# Домашнее задание к занятию "`Docker. Часть 2`" - `Сивков Александр`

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

### Задание 8

![Удаление контейнеров, сетей и томов](./img/dz/3.png)
![Контейнеры больше не работают](./img/dz/4.png)

---

### Задание 9

![Скриншот в AlertManager](./img/dz/5.png)
---

### Задание 10

`1. Описание процесса развёртывания
    Подготовлен чистый хост (ОС Linux без предварительно скачанных Docker-образов и созданных томов), установлены git, Docker Engine и Docker Compose.
    Склонирован репозиторий с файлом docker-compose.yaml и директорией configs/ (конфигурации для Prometheus, Grafana и Alertmanager).
    В директории проекта выполнена команда docker compose up -d.
    Docker автоматически:
        скачал актуальные образы (prom/prometheus, prom/pushgateway, grafana/grafana, prom/alertmanager) из Docker Hub;
        создал изолированную сеть sivkov-av-my-netology-hw с подсетью 10.5.0.0/16 и именованные тома (prometheus-data, grafana-data, alertmanager-data);
        смонтировал конфигурационные файлы и запустил контейнеры в заданной через depends_on очерёдности (pushgateway и alertmanager → prometheus → grafana).
    Проверена работоспособность стека: docker compose ps показал статус Up у всех сервисов, отправка тестовой метрики через curl в Pushgateway успешно отобразилась в Prometheus, Grafana и Alertmanager.
2. Зачем может понадобиться такой способ развёртывания
    Гарантия воспроизводимости (Infrastructure as Code): проверка на чистом хосте доказывает, что проект полностью описан в коде и не зависит от локального кэша, старых томов или ручных правок на машине разработчика (решает проблему «у меня локально работает»).
    Аварийное восстановление (Disaster Recovery): при полном выходе сервера из строя всю инфраструктуру можно за пару минут поднять с нуля на новой машине одной командой из Git-репозитория.
    Быстрое тиражирование и перенос: удобно для миграции на другой сервер/в облако, а также для быстрого поднятия идентичных тестовых, стейджинговых и продакшен-окружений или онбординга новых разработчиков.
    Выявление скрытых ошибок конфигурации: запуск без кэша сразу подсвечивает забытые в репозитории конфиги, неверные пути монтирования или проблемы с инициализацией баз (например, применение пароля из custom.ini в Grafana, которое срабатывает только на пустом томе).`
---
