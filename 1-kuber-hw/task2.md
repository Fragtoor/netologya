`kubectl apply -f redis.yaml` - применение манифеста
`kubectl get deploy,pods,svc` - проверка статуса
`kubectl exec -it deploy/redis -- redis-cli ping` - проверка, что redis отвечает без пароля
