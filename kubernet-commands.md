```bash
kubectl version
kubectl config current-context          # текущий контекст
kubectl config get-contexts minikube    # Посмотрим конфигурацию этого контекста
kubectl get pods                        # список подов (pods) в текущем контексте
kubectl get nodes                       # список нод кластера
kubectl get nodes --output wide         # расширенная информация по списку нод кластера
kubectl get --raw='/readyz'             # Работа с api кластера
kubectl get --raw='/readyz?verbose'
```

```shell
$ kubectl get pods --watch
$ kubectl --namespace kube-system get pods
NAME                               READY   STATUS    RESTARTS      AGE
coredns-559f6c778d-d4b72           1/1     Running   1 (21m ago)   18h
etcd-minikube                      1/1     Running   1 (21m ago)   18h
kindnet-pndsv                      1/1     Running   1 (21m ago)   18h
kube-apiserver-minikube            1/1     Running   1 (21m ago)   18h
kube-controller-manager-minikube   1/1     Running   1 (21m ago)   18h
kube-proxy-zjkh2                   1/1     Running   1 (21m ago)   18h
kube-scheduler-minikube            1/1     Running   1 (21m ago)   18h
storage-provisioner                1/1     Running   2 (20m ago)   18h
```

```shell
kubectl --kubeconfig "$HOME/.kube/k8s-lab.conf" get pods -A
```

Установка context для kubectl
```shell
export KUBECONFIG="$HOME/.kube/k8s-lab.conf"
kubectl config get-contexts
kubectl config use-context ИМЯ_ИЗ_КОЛОНКИ_NAME
kubectl get nodes
```

Вернуться к прежнему контексту:
```shell
unset KUBECONFIG
```


```shell
kubectl api-resources                       # Поддерживаемые API ресурсы кластера:
kubectl explain limitranges                 # Документация по сущностям:
kubectl describe pod nginx                  # Дополнительная информация о сущности
kubectl logs nginx                          # Логи приложения
kubectl exec -it nginx -- bash              # exec в container
kubectl port-forward nginx 8080:80          # Проксированием портов на локальную машину, откуда запускается команда kubectl
kubectl port-forward service/nginx 8080:80  # Проксированием портов на локальную машину, откуда запускается команда kubectl через service
kubectl get endpoints nginx                 # Service — стабильная точка входа, а Endpoints — его текущие backend-адреса
kubectl get persistentvolumeclaim           # Информация по persistentvolumeclaim
kubectl get persistentvolume                # Информация по persistentvolume
kubectl get pv,pvc                          # Предидущие две команды
kubectl get all                             # Просмотр всех сущностей
kubectl get deployments.apps traefik -n traefik -o yaml > deployment_traefik.yml # Экспорт сущности deployments.apps/traefik в yaml файл
kubectl get pod traefik -n traefik -o yaml > pod_traefik.yml                     # Экспорт сущности pod/traefik в yaml файл

kubectl rollout history deployment zpanel-backend                                # История
kubectl rollout undo deployment/zpanel-backend --to-revision=2                   # Откатится к истории REVISION=2
kubectl rollout pause                                                            # притормозить процессы rollout
kubectl rollout resume                                                           # возобновить процессы rollout

kubectl scale deployment/zpanel-backend --replicas=3                             # Увеличиваем кол-во подов для deployment
kubectl autoscale deployment/backend-report --min=3 --max=10 --cpu-percent=80

kubectl get nodes --show-labels                              # Отображение меток для Node
kubectl label nodes k8s-worker1 cpu=highPerformance          # Назначение метки для k8s-worker1 - cpu=highPerformance
kubectl get nodes -L cpu
kubectl delete pod nginx && kubectl apply -f first_pod.yml   # Пересоздание pod 
kubectl label node k8s-worker2 cpu-                          # Удаление метки

```

Установка Metrics API:
```shell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```


Создание секретов для тестов
```shell
kubectl create secret generic nginx --from-literal=dbname=postgres --from-literal=host=db-postgre --from-literal=password=QWERTY123 --from-literal=username=postgres
kubectl get secrets 
kubectl describe secrets nginx
kubectl get secrets nginx -o jsonpath='{.data}' # Вывод секретов в base64
{"dbname":"cG9zdGdyZXM=","host":"ZGItcG9zdGdyZQ==","password":"UVdFUlRZMTIz","username":"cG9zdGdyZXM="}
echo 'cG9zdGdyZXM=' | base64 --decode           # Декодируем base64
kubectl delete secret nginx
```

Установка Helm:
```shell
sudo apt update
sudo apt install -y curl ca-certificates
cd /tmp
curl -fLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz
curl -fLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz.sha256sum
sha256sum -c helm-v4.3.3-linux-amd64.tar.gz.sha256sum
tar -xzf helm-v4.3.3-linux-amd64.tar.gz
sudo install -m 0755 linux-amd64/helm /usr/local/bin/helm
helm version --short
```

Команды Helm:
```shell
helm lint ./<chart-name>                                        # Линтер Helm
helm template ./<chart_name>                                    # манифест с подставленными переменными
helm package ./<chart_name>                                     # создать пакет
helm install <name> ./<chart_name>                              # Установка chart
helm install --set image.tag=1.21.5 nginx ./nginx-test          # Переопределить переменную 
helm get all nginx                                              # Поссмотреть информацию о шаблонах и значениях переменных, которые отправил Helm
helm upgrade nginx ./nginx-test                                 # Выпуск нового релиза

# Взять текущие переменные, которые использовались в чарте -> поменять значения переменных (если нужно) -> обновить релиз с новыми значениями из файла
$ helm get values nginx > my.values
$ helm upgrade nginx./nginx-test --values my.values

helm history nginx                                              # информация о релизах
helm rollback <name> revision_number                            # Откатимся на 1 релиз (При rollback создаётся новый релиз)
helm uninstall <name>                                           # Уничтожение релиза 
kubectl rollout undo                                            # откатить изменения в Kubernetes кластере без сторонних средств

# Положить чарт в репозитарий
curl -u <username>:<password> http://<host>:<port>/repository/<repository_name>/ --upload-file <package_name>
# Добавить репозитарий
helm repo add <helm_repository_name> http://<host>:<port>/repository/<nexus_repository_name>/ --username <username> --password <password>
helm repo list                                                  # Отобразим подключенные репозитарии
# без <helm_repository_name> обновить информацию для всех репозиториев
helm repo update <helm_repository_name>

# Для поиска использует кэш, который создал helm repo update
# Если не указать <helm_repository_name>, то поиск будет идти по всем подключённым репозиториям
#  --version для поиска конкретной версии
helm search repo <helm_repository_name>

$ helm install <helm_repository_name> <chart_name> --version <chart_version>  # установка
$ helm upgrade <name> <helm_repository_name>/<chart_name>                     # обновление
```

Установка Ingress контроллера на основе Traefik:
```shell
helm upgrade --install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --values traefik-values.yaml
```

Создание tls для ArgoCD:
```shell
mkdir -p ~/argocd-tls
cd ~/argocd-tls

openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout argocd.test.key \
  -out argocd.test.crt \
  -subj "/CN=argocd.test" \
  -addext "subjectAltName=DNS:argocd.test"
  
kubectl -n argocd create secret tls argocd-ingress-tls \
--cert=argocd.test.crt \
--key=argocd.test.key
```


```shell
helm upgrade --install my-grafana grafana-community/grafana \
  --namespace monitoring \
  --values grafana-values.yaml \
  --wait
```

Loki install:
```shell
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm search repo grafana-community/loki --versions | head
helm upgrade --install loki grafana-community/loki \
  --namespace loki \
  --create-namespace \
  --values values-loki.yaml \
  --wait \
  --version 22.8.0 \
  --timeout 10m
```

Alloy install:
```shell
helm upgrade --install alloy grafana/alloy \
  --namespace logging-agent \
  --create-namespace \
  --values values-alloy.yaml \
  --wait \
  --timeout 10m

```

Установка Prometheus:
```shell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack --versions | head
kubectl create namespace monitoring

helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.11.2 \
  --values  install-values.yml
  
  
helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version 96.11.2 \
  -f metrics-store.yml
```
