# Kyverno: policy as code

## O que é

**Kyverno** é uma **engine de políticas para Kubernetes** que usa **YAML nativo**. É um projeto da **CNCF**.

## Admission Controller

O Admission Controller **intercepta as requisições ANTES de salvar no etcd**. É nesse ponto que as políticas podem validar ou modificar um recurso.

```text
Requisição (ex.: kubectl apply) → API Server → Admission Controller (Kyverno) → etcd
```

## Tipos de regra

| Tipo | O que faz | Exemplo |
| --- | --- | --- |
| **VALIDATE** | Bloqueia o recurso se ele não cumprir a regra | Exigir label, bloquear `latest` |
| **MUTATE** | Modifica o recurso automaticamente | Adicionar label padrão |
| **GENERATE** | Cria recursos derivados automaticamente | `NetworkPolicy` para cada namespace |

## Boa prática: Audit antes de Enforce

1. Comece com o modo **Audit** para entender o impacto.
2. Depois migre para **Enforce**.

| Modo | Comportamento |
| --- | --- |
| **Audit** | Registra a violação nos relatórios, mas permite o recurso |
| **Enforce** | Bloqueia o recurso que viola a regra |

> ⚠️ **Atenção:** `Enforce` é o termo das políticas clássicas (`ClusterPolicy`). Nas políticas do tipo `ValidatingPolicy`, usadas nesta pasta, o campo é `spec.validationActions` e os valores equivalentes são `Audit` e `Deny` (bloqueia). O [`validating-policy.yaml`](validating-policy.yaml) não define esse campo, então usa o padrão, `Deny`: ele já bloqueia, sem passar por uma fase de auditoria.

## Manifestos desta pasta

| Arquivo | Tipo | Nome | Objetivo |
| --- | --- | --- | --- |
| [`validating-policy.yaml`](validating-policy.yaml) | `ValidatingPolicy` | `require-labels` | Exigir as labels `app` e `version` nos Pods (criação e atualização) |
| [`mutating-policy.yaml`](mutating-policy.yaml) | `MutatingPolicy` | `add-safe-to-evict` | Adicionar a anotação `cluster-autoscaler.kubernetes.io/safe-to-evict: "true"` em Pods com volume `emptyDir` ou `hostPath` que ainda não a tenham |

A mensagem exibida pela política de validação é: `Pods must have 'app' and 'version' labels`.

```bash
kubectl apply -f validating-policy.yaml
kubectl apply -f mutating-policy.yaml
```

> ⚠️ **Atenção:** do jeito que estão, os manifestos têm problemas e não devem funcionar como descrito:
>
> **Nos dois arquivos**
> - `apiVersion: policies.kyverno.io/v2`: a documentação usa `policies.kyverno.io/v1` (ou `v1beta1` em versões anteriores) para esses tipos.
> - `apiGroups: ["v1"]`: o grupo core é a string vazia, e a versão vai em outro campo. O correto é `apiGroups: [""]` com `apiVersions: ["v1"]`.
>
> **`validating-policy.yaml`**
> - `mode: kubernetes`: o valor é `Kubernetes`, com K maiúsculo.
> - `object.metadata.labels.orValue([])`: `orValue` só funciona com acesso opcional, e labels são um mapa, não uma lista. O correto é `object.metadata.?labels.orValue({})`.
>
> **`mutating-policy.yaml`**
> - `object.metadata.annotations."cluster-autoscaler..."` não é sintaxe CEL válida. Para testar a chave, use `"cluster-autoscaler.kubernetes.io/safe-to-evict" in object.metadata.annotations`.
> - `mutations: - set: {path, value}` não existe na `MutatingPolicy`. É preciso usar `patchType: ApplyConfiguration` (com `applyConfiguration.expression`) ou `patchType: JSONPatch` (com `jsonPatch.expression`).

## Observação

Vale bastante a pena dar uma olhada na [documentação do Kyverno](https://kyverno.io/docs/) para entender melhor.
