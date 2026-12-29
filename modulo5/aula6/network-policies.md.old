## Network Policies
- NetworkPolicy = "firewall" para Pods — controla tráfego de rede ENTRE Pods.
- Regra default do K8s = por padrão, TODOS os Pods falam com TODOS (egress/ingress).
- CNI precisa suportar NetworkPolicy; Calico sim (Cilium também suporta).
- Ingress = tráfego de ENTRADA no Pod / Egress = tráfego de SAÍDA do Pod.
- podSelector = define QUAIS Pods a policy afeta (se vazio = todos do namespace).
- Default Deny = estratégia recomendada: bloquear TUDO primeiro, liberar caso a caso.
- NetworkPolicy é POR NAMESPACE — cada namespace precisa das suas próprias policies.

Obs: para rodar (instalar) o calico, use
```
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/calico.yaml
```