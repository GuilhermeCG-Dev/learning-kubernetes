# HPA (Horizontal Pod Autoescaler)

O HPA é utilizado para **gerenciar a quantidade de pods em tempo real**, com base em métricas.

| Uso de CPU ou memória | Ação do HPA |
| --- | --- |
| Muito alto | Aumenta a quantidade de pods |
| Voltou a abaixar | Diminui a quantidade de pods |

> **Pré-requisito:** o HPA necessita do **metric-server** para funcionar.

---

## Como instalar o metric server

O Metric server é uma ferramenta muito útil para monitorar dados do meu cluster.

### 1. Instalação

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### 2. Patch para o ambiente KIND

Como estamos trabalhando com o ambiente KIND, nosso HTTPS, ou seja, o certificado do cluster, é inseguro e, portanto, inválido. Por isso, precisamos passar um parâmetro para que o metric-server funcione.

| Ambiente | Precisa do patch? |
| --- | --- |
| Nuvem (ex.: EKS) | Não, esse problema não ocorre |
| KIND **local** | Sim |

Este comando `patch` ajusta o metric-server para aceitar TLS inseguro, adicionando o argumento `--kubelet-insecure-tls`:

```bash
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/args/-",
    "value": "--kubelet-insecure-tls"
  }
]'
```

---

## KEDA (Kubernetes Event-Driven Autoscaling)

O KEDA funciona de maneira semelhante ao HPA, mas é **baseado em eventos de aplicações externas**, como:

- uma fila Kafka;
- AWS SQS;
- Prometheus;
- etc.
