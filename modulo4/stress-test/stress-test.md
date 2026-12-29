# Teste de estresse (HPA na prática)

Este teste gera carga em uma aplicação para observar o **HPA** criando e removendo Pods automaticamente.

## Arquivos

| Arquivo | O que é |
|---------|---------|
| [`app-stress.yaml`](./app-stress.yaml) | A aplicação **alvo**: Deployment, Service e HPA |
| [`load-generator.yaml`](./load-generator.yaml) | O **gerador de carga**: Deployment que faz requisições sem parar |

```mermaid
flowchart LR
    L["load-generator"] -->|requisições HTTP| S["stress-app-svc"] --> P["Pods stress-app"]
    M["metrics-server"] -->|uso de CPU| H["HPA"]
    H -->|ajusta réplicas| P
```

---

## `app-stress.yaml`

O arquivo tem três recursos, separados por `---`.

### 1. Deployment `stress-app`

| Configuração | Valor | Para que serve |
|--------------|-------|----------------|
| `image` | `registry.k8s.io/hpa-example` | Servidor PHP que faz um cálculo pesado a cada requisição, para consumir CPU |
| `replicas` | `0` | A aplicação é criada **desligada** |
| `requests` | CPU `100m`, memória `64Mi` | Reserva por Pod. É a **base do percentual** usado pelo HPA |
| `limits` | CPU `200m`, memória `128Mi` | Teto por Pod |
| `readinessProbe` | `GET /` a cada 5s, após 5s | Só envia tráfego para Pods prontos |
| `livenessProbe` | `GET /` a cada 10s, após 10s | Reinicia o container se ele travar |

### 2. Service `stress-app-svc`

Do tipo `ClusterIP` (acesso só interno). Dá um endereço estável aos Pods e distribui as requisições entre eles na porta `80`.

### 3. HPA `stress-app`

| Configuração | Valor | Significado |
|--------------|-------|-------------|
| `minReplicas` / `maxReplicas` | `2` / `10` | Faixa de Pods |
| `averageUtilization` | `50` (CPU) | Mantém a média em 50% do request, ou seja, **50m por Pod** |

**Como ele calcula:**

```
réplicas desejadas = arredonda para cima (réplicas atuais × uso atual / uso alvo)
```

Exemplo: 2 Pods com 150% de uso e alvo de 50% resultam em `2 × 150 / 50 = 6` Pods.

**Velocidade das mudanças (`behavior`):**

| Direção | Janela de estabilização | Limite |
|---------|-------------------------|--------|
| **Subir** | `0s` (reage na hora) | A cada 15s, o **maior** entre dobrar (100%) ou adicionar 4 Pods |
| **Descer** | `60s` | Remove no máximo 50% dos Pods a cada 30s |

Subir rápido evita lentidão. Descer devagar evita que o número de Pods fique oscilando.

---

## `load-generator.yaml`

Um Deployment com a imagem `busybox:1.36` que executa um laço infinito:

```sh
while true; do
  wget -q -O- http://stress-app-svc > /dev/null 2>&1
done
```

- Chama a aplicação pelo **nome do Service**, resolvido pelo DNS do cluster.
- Descarta a resposta: o objetivo é só gerar carga.
- Começa com `replicas: 0`, então **nada acontece até você ligar**.
- Usa pouco recurso (CPU `50m` a `100m`, memória `32Mi` a `64Mi`). Para mais carga, aumente as réplicas.

---

## Como executar

**Pré-requisito:** `metrics-server` instalado (veja [hpa.md](../hpa/hpa.md)).

Rode os comandos a partir de `modulo4/stress-test/`.

### 1. Criar os recursos

```bash
kubectl apply -f app-stress.yaml
kubectl apply -f load-generator.yaml
```

### 2. Ligar a aplicação

```bash
kubectl scale deployment stress-app --replicas=1
```

> ⚠️ Este passo é obrigatório. Com `0` réplicas o HPA fica desativado. Depois de ligado, ele sobe para o mínimo de 2.

### 3. Gerar carga

```bash
kubectl scale deployment load-generator --replicas=1
```

### 4. Acompanhar (um terminal para cada comando)

```bash
kubectl get hpa stress-app --watch
kubectl get pods --watch
kubectl top pods
```

### 5. Parar a carga

```bash
kubectl scale deployment load-generator --replicas=0
```

Após cerca de um minuto, o HPA começa a reduzir os Pods até voltar a 2.

### 6. Limpar

```bash
kubectl delete -f load-generator.yaml
kubectl delete -f app-stress.yaml
```

---

## Pontos de atenção

- Rodar `kubectl apply` de novo volta as réplicas para `0`, porque o valor está fixo no manifesto.
- Sob carga alta, as *probes* podem demorar mais que o tempo limite (1s por padrão). Se isso ocorrer, os Pods ficam fora do Service ou são reiniciados. Verifique com `kubectl describe pod <nome-do-pod>`.
