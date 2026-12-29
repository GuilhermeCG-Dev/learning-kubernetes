# 🚀 Guia rápido de Kubernetes com Kind

**Pré-requisitos:** Docker em execução, `kind` e `kubectl` instalados.

> 📁 Os arquivos usados aqui estão em `modulo1/`. Entre na pasta antes de começar:
> ```cmd
> cd modulo1
> ```

---

## 1. Criar o cluster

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

### Exemplo mínimo de `kind-config.yaml`

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
```

Isso cria um cluster com **dois nodes**: o `control-plane`, que gerencia o cluster, e o `worker`, onde as aplicações rodam. Para ter mais workers, repita a linha `- role: worker`.

---

## 2. Trabalhar com Pods

O **Pod** é a menor unidade do Kubernetes: é onde o seu container roda.

```cmd
kubectl apply -f nginx-pod.yaml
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

## 3. Instalar o Ingress Controller

O **Ingress** define regras de acesso HTTP à aplicação. Quem executa essas regras é o **Ingress Controller**, que precisa ser instalado à parte.

```cmd
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

> ⚠️ O projeto `ingress-nginx` anunciou o fim da manutenção para março de 2026. Serve para estudo, mas para projetos novos avalie a **Gateway API**.

---

## 4. Apagar o cluster

```cmd
kind get clusters
kind delete cluster --name kube
```

O primeiro comando lista os clusters existentes. O segundo apaga o cluster escolhido e tudo o que roda nele.

---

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
