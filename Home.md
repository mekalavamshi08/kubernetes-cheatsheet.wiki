Welcome to the kubernetes-cheatsheet wiki!
To expose/use pod outside the cluster by enabling the <external ip> 

Always use the namespace flag either before or after the service name, because Namespace-based scoping is applicable for deployments and services and this points out to the service that is tagged to a specific namespace.

kubectl patch svc service-name -n namespace -p '{"spec":{"externalIPs":["IP"]}}' #Replace IP with the IP which you want to expose. Ex:  kubectl patch svc service-name -n namespace -p '{"spec":{"externalIPs":["192.168.31.161"]}}'


Just include additional option.

kubectl expose deployment hello-world --type=LoadBalancer --name=my-service --external-ip=1.1.1.1 #Not tested by me - need to check

kubectl config set-context --current --namespace=<desired-namespace>
kubectl config view | grep namespace: