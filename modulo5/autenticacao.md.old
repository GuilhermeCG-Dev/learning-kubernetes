## Principais pontos sobre a autenticação no kubernetes

### Kubeconfig
- Kubeconfig = arquivo ~/.kube/config com 3 seções: clusters, users, contexts.
- Kubernetes NÃO gerencia usuários internamente — confia em fontes externas.
- Métodos de autenticação: X.509 (Kind usa este), OIDC (corporativo), tokens.
- Kind já vem com kubeconfig configurado automaticamente ao criar o cluster.

### Acesso de usuário ao cluster
- RBAC = Controle de Acesso Baseado em Papéis — “Você pode fazer isso?”
- Role = permissões DENTRO de um namespace (verbs + resources).
- ClusterRole = permissões no cluster INTEIRO.
- RoleBinding = conecta User/SA a uma Role — sem binding, a Role não faz nada.
- ClusterRoleBinding = conecta User/SA a ClusterRole — CUIDADO: acesso global.
- Verbs = ações: get, list, watch (leitura), create, update, patch, delete (escrita).
- Menor Privilégio = dar SOMENTE o necessário. Use “SA” para testar sem criar credenciais.

### Security context X Pod Security
- SecurityContext = configuração de segurança no nível do Pod ou Container
- runAsNonRoot: true = impede rodar como root — configuração MAIS importante de segurança
- readOnlyRootFilesystem: true = filesystem somente leitura — use emptyDir para /tmp
- allowPrivilegeEscalation: false = bloqueia ganho de privilégios dentro do container
- capabilities: drop: [ALL] = remove todos os poderes Linux, adicione só o necessário
- Pod-level vs Container-level: se configurar nos dois níveis, container tem prioridade

### Pod Security Standards (3 níveis)
- RESTRICTED (mais seguro)
Segurança máxima para produção: `runAsNonRoot`, drop ALL caps, `readOnly`.
### BASELINE (segurança mínima)
Bloqueia configurações perigosas óbvias: `hostNetwork`, `hostPID`, `privileged`.
### PRIVILEGED (sem restrições)
**PERIGOSO!** Sem nenhuma restrição. Pode fazer qualquer coisa no host.

---