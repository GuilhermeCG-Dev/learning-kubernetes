# Aula 2: Pod Security Admission (PSA)

O **PSA** é um recurso nativo do Kubernetes que verifica se os Pods seguem um nível de segurança. A configuração é feita por **labels no namespace**.

## Níveis

| Nível | O que permite |
|-------|---------------|
| `privileged` | Tudo, sem restrições |
| `baseline` | Bloqueia as configurações perigosas mais óbvias |
| `restricted` | O mais rígido, recomendado para produção |

## Modos

| Modo | Quando o Pod viola o nível |
|------|----------------------------|
| `enforce` | O Pod é **rejeitado** |
| `audit` | O Pod é criado, e a violação é registrada no *audit log* |
| `warn` | O Pod é criado, e o usuário recebe um aviso |

## O manifesto

[`namespace-psa.yaml`](./namespace-psa.yaml) cria o namespace `seguro` com `restricted` nos três modos.

O nível `restricted` exige, entre outras regras:

- `runAsNonRoot: true`
- `allowPrivilegeEscalation: false`
- `capabilities.drop: [ALL]`
- `seccompProfile` definido
- sem `hostNetwork`, `hostPID` e `hostIPC`
- sem volumes `hostPath`

## Como testar

Rode a partir de `modulo5/aula2/`.

```bash
kubectl apply -f namespace-psa.yaml
kubectl run teste --image=nginx:1.27 -n seguro
```

O segundo comando deve ser **rejeitado**, com a lista do que falta no Pod.

Trecho que um Pod precisa ter para atender ao `restricted`:

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: nginxinc/nginx-unprivileged:1.27
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```

> A imagem `nginx-unprivileged` foi feita para rodar sem root (escuta na porta `8080`).

## Dica da aula

Peça ajuda a uma IA para subir um nginx **com e sem** essas definições e faça testes para entender as diferenças.

## Limpar

```bash
kubectl delete -f namespace-psa.yaml
```
