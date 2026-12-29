# 🔐 Autenticação e segurança no Kubernetes

Principais pontos sobre autenticação, autorização e segurança de Pods.

---

## 1. Kubeconfig

O **kubeconfig** é o arquivo `~/.kube/config`, com três seções:

| Seção | O que guarda |
|-------|--------------|
| `clusters` | Os clusters que você pode acessar |
| `users` | As credenciais |
| `contexts` | A combinação de um cluster com um usuário |

- O Kubernetes **não gerencia usuários internamente**: ele confia em fontes externas.
- O **Kind** já configura o kubeconfig automaticamente ao criar o cluster.

### Métodos de autenticação

| Método | Onde aparece |
|--------|--------------|
| **X.509** (certificados) | Usado pelo Kind |
| **OIDC** | Ambientes corporativos |
| **Tokens** | — |

---

## 2. Acesso de usuário ao cluster (RBAC)

**RBAC** (Controle de Acesso Baseado em Papéis) responde à pergunta: **"Você pode fazer isso?"**

| Recurso | Função | Alcance |
|---------|--------|---------|
| **Role** | Define permissões (`verbs` + `resources`) | **Dentro** de um namespace |
| **ClusterRole** | Define permissões | No cluster **inteiro** |
| **RoleBinding** | Conecta um User/SA (ServiceAccount) a uma Role | Namespace |
| **ClusterRoleBinding** | Conecta um User/SA a uma ClusterRole | ⚠️ **Cuidado:** acesso global |

> 💡 Sem um binding, a Role **não faz nada**.

> ℹ️ Um `RoleBinding` também pode apontar para uma `ClusterRole`. Nesse caso, as permissões valem só no namespace do binding.

### Verbs (ações)

| Tipo | Verbs |
|------|-------|
| **Leitura** | `get`, `list`, `watch` |
| **Escrita** | `create`, `update`, `patch`, `delete` |

### Menor privilégio

Dê **somente o necessário**. Use uma **SA** (ServiceAccount) para testar sem criar credenciais.

---

## 3. SecurityContext × Pod Security

**SecurityContext** é a configuração de segurança no nível do **Pod** ou do **container**.

| Configuração | Efeito |
|--------------|--------|
| `runAsNonRoot: true` | Impede rodar como root. É a configuração **mais importante** de segurança |
| `readOnlyRootFilesystem: true` | Filesystem somente leitura (use `emptyDir` para `/tmp`) |
| `allowPrivilegeEscalation: false` | Bloqueia o ganho de privilégios dentro do container |
| `capabilities: drop: [ALL]` | Remove todos os poderes Linux; adicione só o necessário |

```yaml
securityContext:
  runAsNonRoot: true
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

> 💡 **Pod × container:** se configurar nos dois níveis, o do **container tem prioridade**. O exemplo acima é de nível de container.

---

## 4. Pod Security Standards (3 níveis)

| Nível | Segurança | O que faz |
|-------|-----------|-----------|
| 🟢 **Restricted** | Máxima, para produção | Exige `runAsNonRoot`, drop de todas as capabilities, `allowPrivilegeEscalation: false` e `seccompProfile` |
| 🟡 **Baseline** | Mínima | Bloqueia configurações perigosas óbvias: `hostNetwork`, `hostPID`, `privileged` |
| 🔴 **Privileged** | Sem restrições | **PERIGOSO!** Pode fazer qualquer coisa no host |

> ⚠️ **Atenção:** o padrão oficial **Restricted** não exige `readOnlyRootFilesystem`. Ele é uma boa prática adicional.
