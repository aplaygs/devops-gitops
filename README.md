# devops-gitops

Учебное приложение Nginx для одноузлового кластера k3d-devops15.
Argo CD читает каталог k8s из main. Внешний манифест argocd/application.yml
связывает репозиторий с пространством devops-demo. Для запуска нужны
установленный Argo CD и созданное пространство devops-demo.

Для проверки запустите в контексте k3d-devops15
`kubectl -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80`
и откройте http://127.0.0.1:8080/.
