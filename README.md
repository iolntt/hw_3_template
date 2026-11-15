## Шаблон для третьего ДЗ по ИПР

Условие дз доступно по [ссылке](https://github.com/Nikfilk2030/missing_semester_hse_cs/blob/main/2026/amcs/year_1/hw_3/README.md)


6 баллов 

services:
  app:
    build: .
    ports:
       - "${APP_PORT:-8080}:8000"
    environment:
      GREETING: "${GREETING}"
      STORAGE: "sqlite"
      DATA_FILE: "/data/counter.db"
    volumes:
      - counter-data:/data

volumes:
  counter-data:

  
настройки берутся из файла .env, подключен volumes: counter-data
1) выполнено дважды 'curl -fsS -X POST http://localhost:8080/increment'
Счетчик 2
2) выполнено 'docker compose down'
'docker compose up'
3) Счетчик сохранился после удаления контейнера
curl -fsS http://localhost:8080/
I@192 hw_3_template % curl -fsS http://127.0.0.1:8080/
{"greeting": "Hello from Compose!", "count": 2, "hostname": "14d57ff1788b", "storage": "sqlite"}% 



8 баллов

services:
  app:
    build: .
    ports:
      - "${APP_PORT}:8000"
    environment:
      GREETING: "${GREETING}"
      STORAGE: "redis"
      REDIS_URL: "redis://redis:6379/0"
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/healthz"]
      interval: 5s
      timeout: 3s
      retries: 3

  redis:
    image: redis:7.4-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 3

volumes:
  redis_data:



1) 2 запроса POST /increment
curl -fsS -X POST http://localhost:8080/increment
curl -fsS -X POST http://localhost:8080/increment
{"greeting": "Hello from Compose!", "count": 1, "hostname": "751ec4131e73", "storage": "redis"}{"greeting": "Hello from Compose!", "count": 2, "hostname": "751ec4131e73", "storage": "redis"}%        

2)docker compose down
docker compose up -d

3)curl -fsS http://localhost:8080/
{"greeting": "Hello from Compose!", "count": 2, "hostname": "267bec4b394f", "storage": "redis"}%              

4)docker compose stop redis

5) curl -i http://localhost:8080/healthz
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.11.18
Date: Sun, 15 Nov 2026 00:05:26 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 19
Cache-Control: no-store

6) curl -i http://localhost:8080/readyz
HTTP/1.0 503 Service Unavailable
Server: BaseHTTP/0.6 Python/3.11.18
Date: Sun, 15 Nov 2026 00:05:34 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 32
Cache-Control: no-store

7)docker compose start redis

8) curl -fsS http://localhost:8080/
{"greeting": "Hello from Compose!", "count": 2, "hostname": "267bec4b394f", "storage": "redis"}%                

9)-fsS -X POST http://localhost:8080/increment
{"greeting": "Hello from Compose!", "count": 3, "hostname": "267bec4b394f", "storage": "redis"}%           