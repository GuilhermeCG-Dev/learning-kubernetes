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

### INGRESS instalar:
```cmd
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

### Dica:
Se voce acha mto chato digitar **kubectl** toda hora que quiser fazer um comando, crie um arquivo (caso não exista) em C:\Users\\*seu_usuario*\Documents\WindowsPowerShell com o nome de
*Microsoft.PowerShell_profile* e adicione *Set-Alias kbc kubectl* no arquivo. 
Salve, feche todos os terminais e agora você pode escrever **kbc** ao invés de **kubectl** (ou qualquer outro alias que vc preferir), ex:
```
kbc get nodes
```
Obs: fuciona no win10 e 11.