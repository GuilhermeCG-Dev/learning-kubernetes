# SA - Service Account

## O que é

**ServiceAccount (SA)** é a identidade para **Pods** dentro do cluster (diferente de *User*, que representa um humano).

Todo Pod já vem com um SA padrão.

## Pontos principais

| Tema | Detalhe |
|---|---|
| **SA `default`** | É criado automaticamente em cada namespace e **NÃO tem permissões RBAC**. |
| **Token** | Token JWT montado em `/var/run/secrets/.../token`. O Pod o usa para se autenticar na API. |
| **RBAC** | Mesmo mecanismo dos usuários (`Role` + `RoleBinding`); o sujeito (*subject*) é um `ServiceAccount`. |
| **Boa prática** | Cada aplicação deve ter seu próprio SA (princípio do menor privilégio). |
| **`automountServiceAccountToken: false`** | Desabilita a montagem do token se o Pod não precisa acessar a API. |

## Exemplo para validar o funcionamento

### Arquivos do exemplo

| Arquivo | Recurso | Função |
|---|---|---|
| `serviceaccount-sa.yaml` | ServiceAccount `dev-sa` | Identidade do Pod no namespace `dev`. |
| `role-sa.yaml` | Role `pod-reader` | Permite `get`, `list` e `watch` em `pods` e `services` no namespace `dev`. |
| `rolebinding-sa.yaml` | RoleBinding `sa-pod-reader-binding` | Liga o `dev-sa` à Role `pod-reader`. |
| `pod-com-sa.yaml` | Pod `debug-pod` | Pod com `kubectl` (imagem `bitnami/kubectl:latest`) que usa o `dev-sa`. |

### Passo a passo

**1.** Rode na ordem: `serviceaccount-sa`, `role-sa`, `rolebinding-sa` e `pode-com-sa`.

```bash
kubectl apply -f serviceaccount-sa.yaml
kubectl apply -f role-sa.yaml
kubectl apply -f rolebinding-sa.yaml
kubectl apply -f pod-com-sa.yaml
```

> ⚠️ **Atenção:** o nome correto do quarto arquivo é `pod-com-sa.yaml` (e não `pode-com-sa`).

> ⚠️ **Atenção:** todos os manifestos usam o namespace `dev`, mas nenhum deles o cria. Se ele ainda não existir, rode antes `kubectl create namespace dev`.

**2.** Execute o comando para entrar no Pod:

```bash
kubectl exec -it debug-pod -n dev -- bash
```

**3.** Depois, dentro do Pod, o comando:

```bash
kubectl get pods -n default
```

### Resultado esperado

Isso deve acusar um **erro**, pois o Pod está executando no namespace `dev` e não tem acesso a outros namespaces.

A restrição vem do RBAC: a `Role` e o `RoleBinding` valem apenas no namespace `dev`.
