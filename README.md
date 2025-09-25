# Домашнее задание к занятию «Helm»

### Цель задания

В тестовой среде Kubernetes необходимо установить и обновить приложения с помощью Helm.

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение, например, MicroK8S.
2. Установленный локальный kubectl.
3. Установленный локальный Helm.
4. Редактор YAML-файлов с подключенным репозиторием GitHub.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Инструкция](https://helm.sh/docs/intro/install/) по установке Helm. [Helm completion](https://helm.sh/docs/helm/helm_completion/).

------

### Задание 1. Подготовить Helm-чарт для приложения

1. Необходимо упаковать приложение в чарт для деплоя в разные окружения. 
2. Каждый компонент приложения деплоится отдельным deployment’ом или statefulset’ом.
3. В переменных чарта измените образ приложения для изменения версии.

my-deployments.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Chart.Name }}
  labels:
    app: {{ .Values.app }}
spec:
  replicas: {{ .Values.repl }}
  selector:
    matchLabels:
      app: {{ .Values.app }}
  template:
    metadata:
      labels:
        app: {{ .Values.app }}
    spec:
      containers:
      - name: {{ .Values.image.namenginx }} 
        image: {{ .Values.image.namenginx }}:latest
      - name: {{ .Values.image.namenetworkmultitool }}  
        image: {{ .Values.image.imagenetworkmultitool }}
        env:
          - name: HTTP_PORT
            value: "{{.Values.image.networkmultitool.port}}"
```
my-service.yaml

```
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc{{ .Chart.Name }}
spec:
  ports:
  - name: {{ .Values.svc.nginxsvc }}
    port: {{ .Values.svc.port }}
  selector:
    app: {{ .Values.app }}
```
values.yaml
```
namespace: app
app: main
name: netology-deployment
image:
  namenginx: nginx
  namenetworkmultitool: network-multitool
  imagenetworkmultitool: wbitt/network-multitool
  networkmultitool:
    port: " 8080 "
repl : 3  
svc:
  nginxsvc: nginx-svc
  port: 80
```
Chart.yaml
```
apiVersion: v2
name: one
description: A Helm chart for Kubernetes

# A chart can be either an 'application' or a 'library' chart.
#
# Application charts are a collection of templates that can be packaged into versioned archives
# to be deployed.
#
# Library charts provide useful utilities or functions for the chart developer. They're included as
# a dependency of application charts to inject those utilities and functions into the rendering
# pipeline. Library charts do not define any templates and therefore cannot be deployed.
type: application

# This is the chart version. This version number should be incremented each time you make changes
# to the chart and its templates, including the app version.
# Versions are expected to follow Semantic Versioning (https://semver.org/)
version: 0.1.0

# This is the version number of the application being deployed. This version number should be
# incremented each time you make changes to the application. Versions are not expected to
# follow Semantic Versioning. They should reflect the version the application is using.
# It is recommended to use it with quotes.
appVersion: "1.16.0"
```

### Задание 2. Запустить две версии в разных неймспейсах

1. Подготовив чарт, необходимо его проверить. Запуститe несколько копий приложения.
2. Одну версию в namespace=app1, вторую версию в том же неймспейсе, третью версию в namespace=app2.
3. Продемонстрируйте результат.
Для запуска нескольких версий меняем в файле:
Chart.yaml -> name и version
Для запуска в другом неймспейсе используем команду
helm install one2 ./netology/   --namespace app1  --create-namespace

<img width="1088" height="537" alt="image" src="https://github.com/user-attachments/assets/fb77ef59-b8f2-4747-b20a-9ccd23ca306b" />



### Правила приёма работы

1. Домашняя работа оформляется в своём Git репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl`, `helm`, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.
