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

Поддерживаемые API ресурсы кластера:
```shell
kubectl api-resources
```