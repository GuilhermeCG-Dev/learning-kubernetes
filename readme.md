### Para rodar essa aplicação: 

```cmd
kind create cluster --name kube --config kind-config.yaml

kubectl get nodes
```

### Para derrubar os clusters: 
```cmd
kind delete cluster --name NOME_DO_CLUSTER
```

### Para rodar os PODS:
Obs: 
- podname = metadata: name: podname (não o nome do arquivo)
- Flag -f = filename (dessa vez sim, o nome do arquivo)
```cmd
kubectl apply -f nginx-pod.yaml
kubectl get pod
kubectl logs podname
kubectl describe pods podname
kubectl delete pod podname1 podname2...
```

### INGRESS intalar:
```cmd
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```