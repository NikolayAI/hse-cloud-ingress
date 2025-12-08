# HSE Cloud Ingress - Веб-приложение с Ingress

Данный проект демонстрирует развертывание веб-приложения в Kubernetes с использованием Ingress и Application Load Balancer (ALB) в Yandex Cloud.

## Архитектура приложения

Приложение состоит из:
- **Frontend**: Nginx-сервер, который обслуживает статические файлы и проксирует API-запросы на backend
- **Backend**: Python Flask приложение с health check endpoints
- **Ingress**: Для маршрутизации трафика через Yandex Cloud ALB

## Предварительные требования

### 1. Настройка ALB в Yandex Cloud

⚠️ **ВАЖНО**: Перед развертыванием приложения необходимо настроить Application Load Balancer в Yandex Cloud:

```bash
# Установите Yandex Cloud CLI и настройте профиль
curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash
yc init

# Создайте сеть (если еще не создана)
yc vpc network create --name k8s-network

# Создайте подсеть (запомните ID подсети - он понадобится в конфигурации)
yc vpc subnet create \
  --name k8s-subnet \
  --network-name k8s-network \
  --zone ru-central1-a \
  --range 10.1.0.0/16

# Получите ID подсети для использования в манифестах
yc vpc subnet list
```

### 2. Настройка Kubernetes кластера

Убедитесь, что у вас есть:
- Работающий Kubernetes кластер в Yandex Cloud
- Установленный `kubectl` с доступом к кластеру
- Установленный ALB Ingress Controller в кластере:

```bash
# Установка ALB Ingress Controller
helm repo add yandex-cloud https://yandex-cloud.github.io/k8s-cloud-connectors/
helm repo update
helm install yc-alb-ingress yandex-cloud/yc-alb-ingress-controller \
  --set-string folderId=<YOUR_FOLDER_ID> \
  --set-string clusterId=<YOUR_CLUSTER_ID>
```

### 3. Обновление конфигурации

Перед развертыванием обновите следующие параметры:

**В файлах манифестов (`manifests/ingress.yaml`) и Helm chart (`helm-charts/my-web-app/values.yaml`):**
- `ingress.alb.yc.io/subnets`: замените на ID вашей подсети
- `host`: замените `myapp.yourdomain.com` на ваш домен

## Способ 1: Развертывание через kubectl

### Шаг 1: Клонирование и переход в директорию
```bash
cd hw-11/hse-cloud-ingress
```

### Шаг 2: Развертывание backend приложения
```bash
kubectl apply -f manifests/backend.yaml
```

### Шаг 3: Развертывание frontend приложения
```bash
kubectl apply -f manifests/frontend.yaml
```

### Шаг 4: Настройка Ingress
```bash
kubectl apply -f manifests/ingress.yaml
```

### Шаг 5: Проверка развертывания
```bash
# Проверить состояние подов
kubectl get pods -n test-app

# Проверить сервисы
kubectl get services -n test-app

# Проверить Ingress
kubectl get ingress -n test-app

# Получить IP адрес Load Balancer
kubectl describe ingress main-ingress -n test-app
```

### Шаг 6: Удаление приложения (при необходимости)
```bash
kubectl delete -f manifests/
```

## Способ 2: Развертывание через Helm

### Шаг 1: Переход в директорию с Helm chart
```bash
cd helm-charts/my-web-app
```

### Шаг 2: Проверка конфигурации (опционально)
```bash
# Просмотр значений по умолчанию
helm show values .

# Проверка синтаксиса шаблонов
helm lint .

# Генерация манифестов без установки (dry-run)
helm template my-web-app . --namespace test-app --create-namespace
```

### Шаг 3: Установка приложения через Helm
```bash
# Создание namespace и установка приложения
helm install my-web-app . --namespace test-app --create-namespace

# Или с кастомными значениями
helm install my-web-app . \
  --namespace test-app \
  --create-namespace \
  --set ingress.host=your-custom-domain.com \
  --set frontend.replicaCount=3 \
  --set backend.replicaCount=2
```

### Шаг 4: Проверка установки
```bash
# Статус Helm релиза
helm status my-web-app -n test-app

# Список установленных релизов
helm list -n test-app

# Проверка ресурсов
kubectl get all -n test-app
```

### Шаг 5: Обновление приложения
```bash
# Обновление с новыми параметрами
helm upgrade my-web-app . \
  --namespace test-app \
  --set replicaCount=5

# Откат к предыдущей версии
helm rollback my-web-app 1 -n test-app
```

### Шаг 6: Удаление приложения
```bash
helm uninstall my-web-app -n test-app
```

## Проверка работы приложения

После успешного развертывания:

1. **Получите внешний IP адрес**:
```bash
kubectl get ingress main-ingress -n test-app -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

2. **Настройте DNS** (если используете домен):
   - Создайте A-запись для вашего домена, указывающую на IP Load Balancer

3. **Протестируйте доступность**:
```bash
# Главная страница
curl http://your-domain.com/

# API endpoint (проксируется на backend)
curl http://your-domain.com/api/

# Health check
curl http://your-domain.com/health
```

## Структура проекта

```
hse-cloud-ingress/
├── manifests/                 # Kubernetes манифесты
│   ├── backend.yaml          # Backend приложение и сервис
│   ├── frontend.yaml         # Frontend приложение и сервис
│   └── ingress.yaml          # Ingress для ALB
├── helm-charts/              # Helm charts
│   └── my-web-app/          # Основной Helm chart
│       ├── Chart.yaml       # Метаданные chart
│       ├── values.yaml      # Значения по умолчанию
│       └── templates/       # Шаблоны Kubernetes ресурсов
└── README.md                # Данная инструкция
```

## Возможные проблемы и решения

1. **Ingress не получает IP адрес**:
   - Проверьте правильность ID подсети в аннотациях
   - Убедитесь, что ALB Ingress Controller установлен

2. **502 Bad Gateway**:
   - Проверьте, что поды backend запущены и готовы
   - Проверьте connectivity между сервисами

3. **DNS не резолвится**:
   - Убедитесь, что A-запись настроена правильно
   - Попробуйте доступ по IP адресу напрямую

## Дополнительные команды для мониторинга

```bash
# Логи подов
kubectl logs -f deployment/frontend-app -n test-app
kubectl logs -f deployment/backend-app -n test-app

# События в namespace
kubectl get events -n test-app --sort-by=.metadata.creationTimestamp

# Описание Ingress с подробной информацией
kubectl describe ingress main-ingress -n test-app
```