# devops-prac-8

Практическая работа: Многоконтейнерные приложения (Docker Compose) и мониторинг (Prometheus + Grafana)


Цель работы

Освоить оркестрацию многоконтейнерных приложений с помощью Docker Compose, развернуть веб-приложение на базе связки Flask + Redis, настроить систему мониторинга доступности и бизнес-метрик на базе Prometheus, Blackbox Exporter и Grafana, а также реализовать сбор и визуализацию пользовательских метрик приложения.

Что было сделано

1. Развёртывание стека Flask + Redis и реализация эндпоинта /metrics
	• Установлен плагин docker-compose-v2.
	• В директории ~/devops9compose подготовлено веб-приложение на Python (app.py), подсчитывающее количество обращений в хранилище Redis (hits) и отдающее текущее значение счётчика в формате метрик Prometheus по маршруту /metrics (view_count{service="Flask-Redis-App"}).
	• Созданы requirements.txt, dockerfile на базе python:3.10-alpine и файл оркестрации compose.yaml (сервис web с пробросом порта 8000:5000 и сервис redis:alpine).
	• Выполнен запуск стека (docker compose up -d), настроен проброс порта 8000 в VirtualBox и проверена работа счётчика посещений через curl и веб-браузер.
2. Развёртывание стека мониторинга (Prometheus, Grafana, Blackbox Exporter)
	• В каталоге ~/devops9prom описан compose.yaml для запуска трёх взаимосвязанных контейнеров: prometheus (порт 9090), grafana (порт 3000, автоподключение источника данных через grafana/datasource.yml и постоянные тома prom_data / grafana_data) и blackbox (prom/blackbox-exporter, порт 9115).
	• В файле prometheus/prometheus.yml настроены задачи сбора метрик (scrape_configs): самодиагностика Prometheus, HTTP-проверка доступности веб-сервисов через модуль http_2xx (blackbox-http для http://10.0.2.15:8000 и внешних ресурсов) и прямой опрос эндпоинта /metrics приложения Flask (view_total).
3. Настройка дашбордов и визуализация метрик в Grafana
	• Выполнен вход в веб-интерфейс Grafana (http://127.0.0.1:3000), импортирован дашборд Blackbox Exporter (HTTP prober) (ID 13659) с отображением статусов (UP, код 200) и задержек ответа проверяемых ресурсов.
	• Добавлена пользовательская панель визуализации (Time series) Visits per second с PromQL-запросом rate(view_count{service="Flask-Redis-App"}[1m]) для отслеживания интенсивности запросов к приложению в реальном времени. [1] (https://grafana.com/grafana/dashboards/13659-blackbox-exporter-http-prober/)
