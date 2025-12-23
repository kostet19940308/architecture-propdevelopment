# Настройка Minikube и RBAC-пользователей

## 1. Запуск Minikube

```bash
minikube start --driver=docker
```


## 2. Создание пользователей, ролей, связки
```bash
kubectl apply -f users.yaml
kubectl apply -f roles.yaml
kubectl apply -f bindings.yaml
```

## 3. Проверка работоспособности
```bash
kubectl auth can-i get pods --as=system:serviceaccount:kube-system:manager
# Вернет yes
kubectl auth can-i delete pods --as=system:serviceaccount:kube-system:manager
# Вернет no
kubectl auth can-i delete pods --as=system:serviceaccount:kube-system:developer
# Вернет yes
```