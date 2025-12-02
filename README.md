# segit

kubectl create deployment mynginx1 --image=nginx
kubectl scale deployment mynginx1 --replicas=4
kubectl expose deployment mynginx1 --type=NodePort --port=80 --target-port=80
kubectl port-forward svc/mynginx1 8081:80
