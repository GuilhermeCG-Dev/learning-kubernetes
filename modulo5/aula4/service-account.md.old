## SA - Service Account

- Todo pod já vem com um SA padrão
- ServiceAccount (SA) = identidade para Pods dentro do cluster (diferente de User humano).
- SA default é criado automaticamente em cada namespace, NÃO tem permissões RBAC.
- Token JWT montado em `/var/run/secrets/.../token` → Pod usa para autenticar na API.
- RBAC para SA = mesmo mecanismo (Role + RoleBinding), sujeito é ServiceAccount.
- Cada aplicação deve ter seu próprio SA (princípio do menor privilégio).
- `automountServiceAccountToken`: false → desabilita se o Pod não precisa acessar a API.

Exemplo para validar o funcionamento:
1. Rode na ordem: serviceaccount-sa, role-sa, rolebinding-sa e pode-com-sa.
2. Execute o comando: ```kubectl exec -it debug-pod -n dev -- bash```
3. Depois, o comando: ```kubectl get pods -n default```

Isso deve acusar um erro, pois o pod está executando no namespace dev e não tem acesso a outros namespaces