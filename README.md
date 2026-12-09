# devops-gitops

Практическая работа № 15: Kubernetes (k3d / K3s) и GitOps с Argo CD.
Маврин, ЭФБО-07-24.

Желаемое состояние приложения `demo-web` хранится в этом репозитории (ветка `main`),
Argo CD получает его по HTTPS и приводит к нему локальный кластер `k3d-devops15`.

## Структура

| Путь | Назначение |
|------|------------|
| `k8s/deployment.yml` | Deployment `demo-web`: 2 реплики `nginx:1.31.10-alpine`, страница `version=$APP_VERSION`, readinessProbe, requests/limits |
| `k8s/service.yml` | Service `demo-web` типа ClusterIP, порт 80, selector `app: demo-web` |
| `argocd/application.yml` | Application Argo CD: источник `main:k8s`, namespace `devops-demo`, auto-sync, `selfHeal: true`, `prune: false` |

## Запуск

```bash
k3d cluster start devops15
kubectl config use-context k3d-devops15
kubectl get nodes
kubectl -n argocd get pods
kubectl -n argocd get application demo-web
kubectl -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80
curl http://127.0.0.1:8080/
```

Интерфейс Argo CD: `kubectl -n argocd port-forward --address 127.0.0.1 svc/argocd-server 8081:443`,
затем https://127.0.0.1:8081 (пользователь admin).

После подключения Argo CD приложение меняется только через коммит в `main`.
Остановка: `k3d cluster stop devops15` (кластер не удалять до КР № 4).
Kubeconfig, пароли и Secret в репозиторий не добавляются.
