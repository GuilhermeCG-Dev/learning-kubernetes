# 🚀 Estudos de Kubernetes com Kind

Repositório criado para estudar **Kubernetes e suas principais funcionalidades** de maneira prática, com um pouco de teoria também.

**Pré-requisitos:** Docker em execução, `kind` e `kubectl` instalados.

---

## 📚 Índice

| Módulo | Assunto | Teoria e anotações |
|--------|---------|--------------------|
| [1. Fundamentos](#modulo-1) | Cluster, Pod, Deployment, Service | [Resumo](modulo1/resumo-teoria-1.md) |
| [2. Aplicações e rede](#modulo-2) | Workloads, Service, Ingress, Gateway API, probes, agendamento | [Resumo](modulo2/resumo-teoria-2.md) |
| [3. Armazenamento](#modulo-3) | ConfigMap, emptyDir, PV e PVC | [Resumo](modulo3/resumo-teoria-3.md) |
| [4. Escalabilidade](#modulo-4) | HPA, VPA, PDB, teste de estresse | [Resumo](modulo4/resumo-teoria-4.md) · [HPA](modulo4/hpa/hpa.md) · [VPA](modulo4/vpa/vpa.md) · [PDB](modulo4/pdb/pdb.md) · [Estresse](modulo4/stress-test/stress-test.md) |
| [5. Segurança](#modulo-5) | Autenticação, RBAC, PSA, Kyverno, NetworkPolicy | [Resumo](modulo5/resumo-teoria-5.md) · [Autenticação](modulo5/autenticacao.md) · [Ferramentas](modulo5/ferramentas-de-seguranca.md) · [aulas](#modulo-5) |

Atalhos: [alias do `kubectl`](#alias) · [Linux / WSL](#linux-wsl)

---

<a id="modulo-1"></a>

## Módulo 1: fundamentos

> 📁 Arquivos em [`modulo1/aula1/`](modulo1/aula1/). Entre na pasta antes de começar:
> ```cmd
> cd modulo1/aula1
> ```

### 1. Criar o cluster

O **Kind** cria um cluster Kubernetes na sua máquina, usando containers Docker como nodes.

```cmd
kind create cluster --name kube --config kind-config.yaml
kubectl get nodes
```

| Parte | O que faz |
|-------|-----------|
| `--name kube` | Dá o nome `kube` ao cluster |
| `--config kind-config.yaml` | Define os nodes (1 control-plane e 3 workers) |
| `kubectl get nodes` | Confirma se os nodes subiram (status `Ready`) |

#### Exemplo mínimo de `kind-config.yaml`

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
```

Isso cria um cluster com **dois nodes**: o `control-plane`, que gerencia o cluster, e o `worker`, onde as aplicações rodam. Para ter mais workers, repita a linha `- role: worker`.

---

### 2. Trabalhar com Pods

O **Pod** é a menor unidade do Kubernetes: é onde o seu container roda.

```cmd
kubectl apply -f arquivo.yaml
kubectl get pod
kubectl describe pod nginx-pod
kubectl logs nginx-pod
kubectl delete pod nginx-pod
```

| Comando | Quando usar |
|---------|-------------|
| `apply` | Criar ou atualizar a partir de um arquivo |
| `get` | Ver a lista e o status |
| `describe` | Investigar detalhes e eventos (ótimo quando algo falha) |
| `logs` | Ver o que a aplicação está imprimindo |
| `delete` | Remover (aceita vários nomes, separados por espaço) |

> 💡 **Nome do arquivo ≠ nome do Pod**
> - Com `-f` (*filename*), você informa o **arquivo**: `nginx-pod.yaml`.
> - Sem `-f`, você informa o **nome do Pod**, definido em `metadata.name`: `nginx-pod`.

---

### 3. Instalar o Ingress Controller

O **Ingress** define regras de acesso HTTP à aplicação. Quem executa essas regras é o **Ingress Controller**, que precisa ser instalado à parte.

```cmd
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

> ⚠️ O projeto `ingress-nginx` anunciou o fim da manutenção para março de 2026. Serve para estudo, mas para projetos novos avalie a **Gateway API**.

---

### 4. Apagar o cluster

```cmd
kind get clusters
kind delete cluster --name kube
```

O primeiro comando lista os clusters existentes. O segundo apaga o cluster escolhido e tudo o que roda nele.

---

<a id="modulo-2"></a>

## Módulo 2: aplicações e rede

Teoria: [resumo do módulo 2](modulo2/resumo-teoria-2.md). Os comandos abaixo partem da pasta `modulo2/`.

| Pasta | O que pratica |
|-------|---------------|
| [`pod/`](modulo2/pod/) | Pod simples, com sidecar e com init container |
| [`deployment/`](modulo2/deployment/) | Deployment (cria também o namespace `default2`) |
| [`daemonset/`](modulo2/daemonset/) | Um Pod por node |
| [`service/`](modulo2/service/) | ClusterIP e NodePort. Aplique o Deployment antes dos Services |
| [`configmap-secret/`](modulo2/configmap-secret/) | ConfigMap e Secret consumidos por um Pod |
| [`health-check/`](modulo2/health-check/) | Liveness e readiness |
| [`kube-scheduler/`](modulo2/kube-scheduler/) | nodeSelector e toleration |
| [`ingress/`](modulo2/ingress/) | Ingress (precisa do Ingress Controller do módulo 1) |
| [`gateway-api/`](modulo2/gateway-api/) | Gateway e HTTPRoute (usa o `cloud-provider-kind`, veja os comentários em `gateway.yaml`) |
| [`ngrok/`](modulo2/ngrok/) | Aplicação demo para expor o cluster na internet (usa o Gateway acima) |

```cmd
kubectl apply -f pod/pod.yaml
```

---

<a id="modulo-3"></a>

## Módulo 3: armazenamento

Teoria: [resumo do módulo 3](modulo3/resumo-teoria-3.md). Arquivos em [`modulo3/aula1/`](modulo3/aula1/).

| Exemplo | Arquivos, na ordem de aplicação |
|---------|---------------------------------|
| ConfigMap | `configmap.yaml`, `configmap-pod.yaml` |
| emptyDir | `emptyDir.yaml` |
| Volume persistente | `pv.yaml`, `pvc.yaml`, `pvc-pod.yaml` |

---

<a id="modulo-4"></a>

## Módulo 4: escalabilidade e disponibilidade

| Tema | Anotação | Precisa instalar |
|------|----------|------------------|
| HPA (mais ou menos Pods) | [hpa.md](modulo4/hpa/hpa.md) | metrics-server |
| VPA (mais ou menos CPU e memória) | [vpa.md](modulo4/vpa/vpa.md) | VPA, do repositório `autoscaler` |
| PDB (mínimo de Pods disponíveis) | [pdb.md](modulo4/pdb/pdb.md) | Nada |
| Teste de estresse | [stress-test.md](modulo4/stress-test/stress-test.md) | metrics-server |

---

<a id="modulo-5"></a>

## Módulo 5: segurança

Comece por [autenticação](modulo5/autenticacao.md) e [ferramentas de segurança](modulo5/ferramentas-de-seguranca.md).

| Aula | Anotação | Precisa instalar |
|------|----------|------------------|
| 1 | [RBAC](modulo5/aula1/rbac.md) | Nada |
| 2 | [Pod Security Admission](modulo5/aula2/pod-security-admission.md) | Nada |
| 3 | [SecurityContext](modulo5/aula3/security-context.md) | Nada |
| 4 | [ServiceAccount](modulo5/aula4/service-account.md) | Nada |
| 5 | [Kyverno](modulo5/aula5/kyverno.md) | Kyverno |
| 6 | [Network Policies](modulo5/aula6/network-policies.md) | Calico (cluster próprio) |

---

<a id="alias"></a>

## 💡 Dica: atalho para o `kubectl`

Crie um **alias** no PowerShell para digitar `kbc` no lugar de `kubectl`.

1. Abra o arquivo de perfil do PowerShell:
   ```powershell
   if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
   notepad $PROFILE
   ```
2. Adicione esta linha e salve:
   ```powershell
   Set-Alias kbc kubectl
   ```
3. Feche e abra o terminal. Pronto:
   ```powershell
   kbc get nodes
   ```

Funciona no Windows 10 e 11. Se o PowerShell bloquear o carregamento do perfil, a causa é a política de execução de scripts (*Execution Policy*).

---

<a id="linux-wsl"></a>

## 🐧 E no Linux / WSL?

Os comandos `kind` e `kubectl` são **os mesmos**. O que muda é o ambiente ao redor:

| Assunto | Windows (PowerShell) | Linux / WSL |
|---------|----------------------|-------------|
| **Docker** | Docker Desktop | Docker Engine. No WSL, também pode ser o Docker Desktop com a *WSL Integration* ativada |
| **Permissão do Docker** | Gerenciada pelo Docker Desktop | Com Docker Engine, adicione seu usuário ao grupo `docker` para não precisar de `sudo` |
| **Instalação** | `kind` e `kubectl` para Windows | Binários para Linux (no WSL, instale **dentro** da distribuição) |
| **Arquivo de perfil** | `$PROFILE` | `~/.bashrc` (ou `~/.zshrc`) |
| **Alias** | `Set-Alias kbc kubectl` | `alias kbc=kubectl` |
| **Caminhos** | `C:\Users\...` | `/home/...`. No WSL, o disco `C:` aparece em `/mnt/c/` |

### Alias no Linux / WSL

```bash
echo "alias kbc=kubectl" >> ~/.bashrc
source ~/.bashrc
kbc get nodes
```

### Permissão do Docker (Docker Engine)

```bash
sudo usermod -aG docker $USER
```

Depois, saia da sessão e entre novamente. Atenção: quem está no grupo `docker` tem, na prática, acesso de administrador à máquina.

> 💡 O Windows e o WSL podem usar o mesmo Docker, mas cada um tem o seu próprio `kubeconfig`. Se o cluster foi criado no Windows e o `kubectl` do WSL não o encontrar, rode no WSL: `kind export kubeconfig --name kube`.
