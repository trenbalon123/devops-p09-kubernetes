# П09 — деплой Flask + Redis в Kubernetes (Minikube)

Перенос связки Flask + Redis в локальный кластер Minikube на Ubuntu 24.04 (10.0.2.15).

Структура:
- `flask_redis/` — `app.py` (счётчик в Redis + вывод имени пода через `socket.gethostname()`), `dockerfile`, `requirements.txt`
- `flask_redis_k8s/` — `flask.yml` (5 реплик), `flask-service.yml` (`LoadBalancer`, 8000 -> 5000), `redis.yml` (1 реплика, селектор с `svc: db`), `redis-service.yml` (`ClusterIP`, 6379)
- `report/Отчет_П09.docx` — ход работы и выводы команд

Кратко по запуску:
```bash
minikube start --driver=docker
docker build -t flask:v1 flask_redis/
minikube image load flask:v1
minikube image load redis:alpine
kubectl apply -f flask_redis_k8s/
minikube tunnel --bind-address 10.0.2.15
```

Проверка обновления на `v5`:
```bash
docker build -t flask:v5 flask_redis/
minikube image load flask:v5
kubectl set image deployments/flask-app flask=flask:v5
kubectl rollout status deployment/flask-app
kubectl describe deployment flask-app
```

Примечание: при первом старте Minikube с зеркала подтянулся `kindnetd` для `arm64`, пришлось вручную загрузить `linux/amd64` образ `kindest/kindnetd:v20250512-df8de77b` и пропатчить `ds/kindnet`.
