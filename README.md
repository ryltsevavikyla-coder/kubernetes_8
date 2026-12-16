# Домашнее задание: Как работает сеть в K8s (Network Policies)



## Манифесты
- [deployments.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/deployments.yaml)
- [services.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/services.yaml)
- [network-policies.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/network-policies.yaml)

## Результат

### Поды
![pods](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/Screenshot%202026-12-16%20175427.png)

### Сервисы
![svc](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/Screenshot%202026-12-16%20175610.png)

### Network Policies
![np](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/Screenshot%202026-12-16%20175700.png)

### Разрешённый трафик (frontend → backend) и Запрещённый трафик (frontend → cache)
![curl-ok](https://github.com/ryltsevavikyla-coder/kubernetes_8/blob/main/Screenshot%202026-12-16%20175252.png)

