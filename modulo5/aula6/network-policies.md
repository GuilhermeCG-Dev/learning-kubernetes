# 🛡️ Network Policies

Uma **NetworkPolicy** é um "firewall" para Pods: ela controla o tráfego de rede **ENTRE** Pods.

---

## 1. Conceitos principais

| Conceito | O que significa |
|----------|-----------------|
| **NetworkPolicy** | "Firewall" para Pods: controla o tráfego de rede entre eles |
| **Ingress** | Tráfego de **ENTRADA** no Pod |
| **Egress** | Tráfego de **SAÍDA** do Pod |
| **podSelector** | Define **QUAIS** Pods a policy afeta (se vazio = **todos** do namespace) |

### Regra padrão do Kubernetes

Por padrão, **TODOS os Pods falam com TODOS** (egress e ingress).

### Escopo

> ℹ️ NetworkPolicy é **POR NAMESPACE**: cada namespace precisa das suas próprias policies.

---

## 2. Requisito: CNI com suporte

O **CNI** (plugin de rede do cluster) precisa suportar NetworkPolicy.

| CNI | Suporta NetworkPolicy? |
|-----|------------------------|
| **Calico** | ✅ Sim |
| **Cilium** | ✅ Sim |

### Instalando o Calico

Para rodar (instalar) o Calico, use:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/calico.yaml
```

No Kind, o cluster precisa ser criado sem o CNI padrão, **antes** de instalar o Calico. O arquivo [`kind-config-calico.yaml`](./kind-config-calico.yaml) faz isso (`disableDefaultCNI: true` e `podSubnet: "192.168.0.0/16"`):

```bash
kind create cluster --name netpol-cluster --config kind-config-calico.yaml
```

> ⚠️ **Atenção:** o comentário do `kind-config-calico.yaml` diz que o `kindnet` (CNI padrão do Kind) não suporta Network Policies. Isso valia para versões antigas: a partir do Kind **v0.24.0**, o `kindnet` também as suporta.

---

## 3. Estratégia recomendada: Default Deny

Bloquear **TUDO** primeiro e depois liberar **caso a caso** (princípio do menor privilégio).

> ⚠️ **Atenção:** o [`netpol-deny-all.yaml`](./netpol-deny-all.yaml) declara apenas `policyTypes: Ingress`. Ele bloqueia todo o tráfego de **entrada** dos Pods do namespace, mas o de **saída (egress) continua liberado**. Para bloquear tudo mesmo, seria preciso incluir também `Egress` (e, nesse caso, liberar o DNS e a saída entre os Pods que precisam se comunicar).

---

## 4. Exemplo prático desta aula

O namespace `loja` tem três aplicações: `frontend`, `api` e `banco` ([`apps-network.yaml`](./apps-network.yaml)). Cada uma usa a imagem `hashicorp/http-echo`, escuta na porta `5678` e é exposta por um Service `ClusterIP` na porta `80`.

### Policies

| Arquivo | Nome da policy | Aplica-se a | Efeito (ingress) |
|---------|----------------|-------------|------------------|
| [`netpol-deny-all.yaml`](./netpol-deny-all.yaml) | `deny-all` | Todos os Pods (`podSelector: {}`) | Bloqueia toda a entrada |
| [`netpol-allow-frontend-to-api.yaml`](./netpol-allow-frontend-to-api.yaml) | `allow-frontend-to-api` | `role: api` | Libera entrada vinda de `role: frontend` |
| [`netpol-allow-api-to-banco.yaml`](./netpol-allow-api-to-banco.yaml) | `allow-api-to-banco` | `role: banco` | Libera entrada vinda de `role: api` |

### Resultado com todas aplicadas

| Origem → Destino | Situação |
|------------------|----------|
| `frontend` → `api` | ✅ Permitido |
| `api` → `banco` | ✅ Permitido |
| `frontend` → `banco` | ❌ Bloqueado (o frontend não tem `role: api`) |
| `banco` → `api` | ❌ Bloqueado |

### Aplicando

```bash
kubectl apply -f apps-network.yaml
kubectl apply -f netpol-deny-all.yaml
kubectl apply -f netpol-allow-frontend-to-api.yaml
kubectl apply -f netpol-allow-api-to-banco.yaml
```
