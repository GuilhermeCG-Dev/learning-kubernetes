# Aula 1: RBAC (controle de acesso baseado em papéis)

RBAC responde à pergunta: **"este usuário pode fazer isso?"**

| Peça | Responde a… |
|------|-------------|
| **Role / ClusterRole** | **O que** pode ser feito |
| **RoleBinding / ClusterRoleBinding** | **Quem** pode fazer |

## Arquivos

| Arquivo | Recurso | O que faz |
|---------|---------|-----------|
| [`role-dev.yaml`](./role-dev.yaml) | Role `dev-role` | Leitura de `pods`, `services` e `deployments` **no namespace `dev`** |
| [`role-binding.yaml`](./role-binding.yaml) | RoleBinding `dev-user-rolebinding` | Entrega a `dev-role` ao usuário `dev-joao` |
| [`cluster-role-viewer.yaml`](./cluster-role-viewer.yaml) | ClusterRole `viewer-global` | Leitura de `pods`, `services`, `namespaces` e `deployments` |
| [`cluster-role-binding.yaml`](./cluster-role-binding.yaml) | ClusterRoleBinding `viewer-global-user-binding` | Entrega a `viewer-global` ao `dev-joao` **no cluster inteiro** |

"Leitura" significa os verbs `get`, `list` e `watch`.

```mermaid
flowchart LR
    U["User dev-joao"] --> RB["RoleBinding"] --> R["Role<br/>namespace dev"]
    U --> CRB["ClusterRoleBinding"] --> CR["ClusterRole<br/>cluster inteiro"]
```

## Como testar

O usuário `dev-joao` não precisa existir de verdade: o `--as` faz o `kubectl` perguntar ao cluster como se fosse ele.

Rode a partir de `modulo5/aula1/`.

### 1. Permissão só no namespace

```bash
kubectl create namespace dev
kubectl apply -f role-dev.yaml
kubectl apply -f role-binding.yaml

kubectl auth can-i list pods -n dev --as dev-joao        # yes
kubectl auth can-i list pods -n default --as dev-joao    # no
kubectl auth can-i delete pods -n dev --as dev-joao      # no
```

> Se o namespace `dev` já existir, ignore o erro do primeiro comando.

### 2. Permissão no cluster inteiro

```bash
kubectl apply -f cluster-role-viewer.yaml
kubectl apply -f cluster-role-binding.yaml

kubectl auth can-i list pods -n default --as dev-joao    # yes
kubectl auth can-i delete pods -n default --as dev-joao  # no
```

> ⚠️ Com o ClusterRoleBinding, `dev-joao` passa a ler recursos de **todos** os namespaces. Use só quando for realmente necessário (menor privilégio).

### 3. Limpar

```bash
kubectl delete -f cluster-role-binding.yaml -f cluster-role-viewer.yaml -f role-binding.yaml -f role-dev.yaml
```
