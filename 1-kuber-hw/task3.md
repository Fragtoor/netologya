1) `kubectl exec -it deploy/redis -- ps aux`
2) `kubectl logs deploy/redis --since=5m`
3) `kubectl delete pod -l app=redis`
4) `kubectl port-forward deploy/redis 6379:6379`
