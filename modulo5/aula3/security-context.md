# Aula 3: SecurityContext

O **SecurityContext** define, no próprio manifesto, com quais privilégios o Pod e seus containers rodam.

- **No Pod** (`spec.securityContext`): vale para todos os containers.
- **No container** (`containers[].securityContext`): vale só para ele e, em caso de conflito, **tem prioridade**.

## Arquivos

| Arquivo | Pod | O que demonstra |
|---------|-----|-----------------|
| [`pod-non-root.yaml`](./pod-non-root.yaml) | `pod-non-root` | Rodar sem root |
| [`pod-capabilites-all.yaml`](./pod-capabilites-all.yaml) | `pod-no-caps` | Rodar sem root e com o mínimo de *capabilities* |

## Configurações usadas

| Configuração | Efeito | Onde aparece |
|--------------|--------|--------------|
| `runAsNonRoot: true` | Impede executar como root | Nos dois |
| `runAsUser: 1000` / `runAsGroup: 1000` | Define o usuário e o grupo do processo | Nos dois |
| `allowPrivilegeEscalation: false` | Impede ganhar privilégios depois de iniciado | Nos dois |
| `capabilities.drop: [ALL]` | Remove todos os poderes especiais do Linux | `pod-no-caps` |
| `capabilities.add: [NET_BIND_SERVICE]` | Permite usar portas abaixo de `1024` | `pod-no-caps` |

**Capabilities** são os poderes do root divididos em partes. A ideia é remover todas e devolver só o necessário.

## Como testar

Rode a partir de `modulo5/aula3/`.

```bash
kubectl apply -f pod-non-root.yaml
kubectl apply -f pod-capabilites-all.yaml
kubectl get pods
kubectl logs pod-non-root
```

## Pontos de atenção

> ⚠️ Os dois Pods **devem falhar** (`CrashLoopBackOff`). A imagem oficial `nginx:1.27` espera iniciar como root e, com o usuário `1000`, não consegue escrever em `/var/cache/nginx`. Para funcionar sem root, use uma imagem como `nginxinc/nginx-unprivileged`, que escuta na porta `8080`.

> ⚠️ Em um processo que **não é root**, adicionar `NET_BIND_SERVICE` normalmente não tem efeito sozinho. Prefira usar uma porta acima de `1024`.

> ⚠️ Esses manifestos também não passam no nível `restricted` da [aula 2](../aula2/pod-security-admission.md): falta o `seccompProfile`, e o `pod-non-root` não remove as *capabilities*.

## Limpar

```bash
kubectl delete -f pod-non-root.yaml -f pod-capabilites-all.yaml
```
