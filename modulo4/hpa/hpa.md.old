# HPA (Horizontal Pod Autoescaler):
Utilizado para gerenciar quantidade de pods em tempo real, baseado em métricas. Se tiver usando muita CPU ou memória, aumenta a quantidade de pods, e diminui quando abaixar.
Ele necessita do metric-server para funcionar:

## Como instalar o metric server

Metric server é uma ferramenta muito útil para monitorar dados do meu cluster:
```
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Como estamos trabalhando com o ambiente KIND, nosso HTTPS, ou seja, o certificado do cluster, é inseguro e portanto inválido. Por isso, precisamos passar um parâmetro para que o metric-server funcione. Em versões na nuvem, como no EKS, esse problema não ocorre. No entanto, como estamos usando KIND **local**, precisamos aplicar um patch. Esse comando patch ajusta o metric-server para aceitar TLS inseguro:
```
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/args/-",
    "value": "--kubelet-insecure-tls"
  }
]'
```

## KEDA (Kubernetes Event-Driven Autoscaling):
Funciona de maneira semelhante mas é baseado em eventos de aplicações externas, como uma fila kafka, AWS SQS, Prometheus, etc.
