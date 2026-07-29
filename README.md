# Домашнее задание к занятию «Helm»

**Выполнил:** Студент курса Гридин ВА  
**Дата:** 29 июля 2026 г.  
**Среда:** Minikube (v1.38.1), `kubectl` (v1.35.1), `Helm` (v4.2.3)

---

## Исходный код и манифесты

### Helm-чарт `my-app`
* [my-app/Chart.yaml](./my-app/Chart.yaml) — Метаданные чарта.
* [my-app/values.yaml](./my-app/values.yaml) — Значения по умолчанию (`frontend` & `backend`).
* [my-app/templates/frontend-deployment.yaml](./my-app/templates/frontend-deployment.yaml) — Шаблон Deployment фронтенда (`nginx`).
* [my-app/templates/frontend-service.yaml](./my-app/templates/frontend-service.yaml) — Шаблон Service фронтенда.
* [my-app/templates/backend-deployment.yaml](./my-app/templates/backend-deployment.yaml) — Шаблон Deployment бэкенда (`multitool`).
* [my-app/templates/backend-service.yaml](./my-app/templates/backend-service.yaml) — Шаблон Service бэкенда.

### Конфигурации версий
* [values-v1.yaml](./values-v1.yaml) — Переменные для версии v1.0 (`nginx:1.25.4`).
* [values-v2.yaml](./values-v2.yaml) — Переменные для версии v2.0 (`nginx:1.25.5`).
* [values-v3.yaml](./values-v3.yaml) — Переменные для версии v3.0 (`nginx:alpine`).

---

## Задание 1. Подготовить Helm-чарт для приложения

### 1.1. Структура Helm-чарта
Подготовлен собственный Helm-чарт `my-app`, упаковывающий приложение из двух отдельных компонентов (`frontend` и `backend`), каждый из которых разворачивается индивидуальным `Deployment` и `Service`.

Структура каталогов:
```text
my-app/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── _helpers.tpl
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── frontend-deployment.yaml
    └── frontend-service.yaml
```

### 1.2. Параметризация образов в `values.yaml`
Для изменения версий контейнеров образы вынесены в файлы конфигурации:

Фрагмент [`my-app/values.yaml`](./my-app/values.yaml):
```yaml
releaseVersion: "default"

frontend:
  replicaCount: 1
  image:
    repository: nginx
    tag: "1.25.4"

backend:
  replicaCount: 1
  image:
    repository: wbitt/network-multitool
    tag: "latest"
  env:
    httpPort: "8080"
    httpsPort: "11443"
```

### 1.3. Валидация синтаксиса чарта (`helm lint`)
Выполняем проверку синтаксиса чарта:

```bash
helm lint ./my-app
```

Вывод команды:
```console
==> Linting ./my-app
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

---

## Задание 2. Запустить две версии в разных неймспейсах

### 2.1. Создание пространств имен
Создаем неймспейсы `app1` и `app2`:

```bash
kubectl create namespace app1
kubectl create namespace app2
```

### 2.2. Запуск нескольких копий и версий приложения через Helm
Разворачиваем три релиза приложения с использованием файлов значений `values-v1.yaml`, `values-v2.yaml`, `values-v3.yaml`:

1. **Релиз `app-v1` (версия 1.0 в namespace `app1`):**
```bash
helm install app-v1 ./my-app -n app1 -f values-v1.yaml
```

2. **Релиз `app-v2` (версия 2.0 в том же namespace `app1`):**
```bash
helm install app-v2 ./my-app -n app1 -f values-v2.yaml
```

3. **Релиз `app-v3` (версия 3.0 в namespace `app2`):**
```bash
helm install app-v3 ./my-app -n app2 -f values-v3.yaml
```

### 2.3. Проверка установленных релизов (`helm list -A`)

Выполняем команду просмотра всех релизов во всех неймспейсах:
```bash
helm list -A
```

Вывод команды:
```console
NAME    NAMESPACE REVISION UPDATED                             STATUS   CHART       APP VERSION
app-v1  app1      1        2026-07-29 20:24:06.98955 +0300 MSK deployed my-app-0.1.0 1.0.0      
app-v2  app1      1        2026-07-29 20:24:07.170235 +0300 MSK deployed my-app-0.1.0 1.0.0      
app-v3  app2      1        2026-07-29 20:24:07.317584 +0300 MSK deployed my-app-0.1.0 1.0.0      
```

---

### 2.4. Результаты развертывания по пространствам имен

#### Ресурсы в namespace `app1` (`kubectl get all -n app1 -o wide`):
```console
NAME                                          READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
pod/app-v1-my-app-backend-69bcd65588-nr5hb    1/1     Running   0          40s   10.244.0.45   minikube   <none>           <none>
pod/app-v1-my-app-frontend-7c679bbb9c-m4gtv   1/1     Running   0          40s   10.244.0.44   minikube   <none>           <none>
pod/app-v2-my-app-backend-578b7f779d-4vfvw    1/1     Running   0          40s   10.244.0.49   minikube   <none>           <none>
pod/app-v2-my-app-frontend-566d485846-n2tgb   1/1     Running   0          40s   10.244.0.50   minikube   <none>           <none>

NAME                             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE   SELECTOR
service/app-v1-my-app-backend    ClusterIP   10.97.91.27     <none>        8080/TCP   40s   app.kubernetes.io/instance=app-v1,component=backend
service/app-v1-my-app-frontend   ClusterIP   10.97.185.22    <none>        80/TCP     40s   app.kubernetes.io/instance=app-v1,component=frontend
service/app-v2-my-app-backend    ClusterIP   10.97.99.201    <none>        8080/TCP   40s   app.kubernetes.io/instance=app-v2,component=backend
service/app-v2-my-app-frontend   ClusterIP   10.106.100.51   <none>        80/TCP     40s   app.kubernetes.io/instance=app-v2,component=frontend

NAME                                     READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES                           SELECTOR
deployment.apps/app-v1-my-app-backend    1/1     1            1           40s   backend      wbitt/network-multitool:latest   app.kubernetes.io/instance=app-v1,component=backend
deployment.apps/app-v1-my-app-frontend   1/1     1            1           40s   frontend     nginx:1.25.4                     app.kubernetes.io/instance=app-v1,component=frontend
deployment.apps/app-v2-my-app-backend    1/1     1            1           40s   backend      wbitt/network-multitool:latest   app.kubernetes.io/instance=app-v2,component=backend
deployment.apps/app-v2-my-app-frontend   1/1     1            1           40s   frontend     nginx:1.25.5                     app.kubernetes.io/instance=app-v2,component=frontend
```

#### Ресурсы в namespace `app2` (`kubectl get all -n app2 -o wide`):
```console
NAME                                         READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
pod/app-v3-my-app-backend-7fbf6cbdbd-7p8kr   1/1     Running   0          40s   10.244.0.47   minikube   <none>           <none>
pod/app-v3-my-app-frontend-9f67cbd74-wstb8   1/1     Running   0          40s   10.244.0.48   minikube   <none>           <none>

NAME                             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE   SELECTOR
service/app-v3-my-app-backend    ClusterIP   10.108.0.13     <none>        8080/TCP   40s   app.kubernetes.io/instance=app-v3,component=backend
service/app-v3-my-app-frontend   ClusterIP   10.107.207.38   <none>        80/TCP     40s   app.kubernetes.io/instance=app-v3,component=frontend

NAME                                     READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES                           SELECTOR
deployment.apps/app-v3-my-app-backend    1/1     1            1           40s   backend      wbitt/network-multitool:latest   app.kubernetes.io/instance=app-v3,component=backend
deployment.apps/app-v3-my-app-frontend   1/1     1            1           40s   frontend     nginx:alpine                     app.kubernetes.io/instance=app-v3,component=frontend
```

---

### 2.5. Детальная проверка используемых версий контейнеров

#### В пространстве имен `app1`:
```bash
kubectl get pods -n app1 -o "custom-columns=NAME:.metadata.name,STATUS:.status.phase,IMAGE:.spec.containers[*].image,VERSION:.metadata.labels.version"
```
Вывод:
```console
NAME                                      STATUS    IMAGE                            VERSION
app-v1-my-app-backend-69bcd65588-nr5hb    Running   wbitt/network-multitool:latest   v1.0
app-v1-my-app-frontend-7c679bbb9c-m4gtv   Running   nginx:1.25.4                     v1.0
app-v2-my-app-backend-578b7f779d-4vfvw    Running   wbitt/network-multitool:latest   v2.0
app-v2-my-app-frontend-566d485846-n2tgb   Running   nginx:1.25.5                     v2.0
```

#### В пространстве имен `app2`:
```bash
kubectl get pods -n app2 -o "custom-columns=NAME:.metadata.name,STATUS:.status.phase,IMAGE:.spec.containers[*].image,VERSION:.metadata.labels.version"
```
Вывод:
```console
NAME                                     STATUS    IMAGE                            VERSION
app-v3-my-app-backend-7fbf6cbdbd-7p8kr   Running   wbitt/network-multitool:latest   v3.0
app-v3-my-app-frontend-9f67cbd74-wstb8   Running   nginx:alpine                     v3.0
```

---

## Заключение
1. Успешно подготовлен собственный мульти-компонентный Helm-чарт `my-app` (`frontend` и `backend`), вынесены переменные конфигурации версий образов контейнеров.
2. Проведена синтаксическая валидация чарта через `helm lint`.
3. Запущены 3 независимые релиза приложения в двух разных пространствах имен:
   - `app-v1` в `app1` (версия `nginx:1.25.4`).
   - `app-v2` в `app1` (версия `nginx:1.25.5`).
   - `app-v3` в `app2` (версия `nginx:alpine`).
4. Подтверждена изолированность и корректность работы всех копий приложений во всех пространствах имен с помощью команд `helm list -A` и `kubectl`.
