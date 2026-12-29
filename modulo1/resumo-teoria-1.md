# 📘 Módulo 1 — Resumo teórico

> Fundamentos: do container ao primeiro cluster Kubernetes.
> Foco na **ideia por trás de cada conceito**, não nos comandos ou nomes usados na prática.

---

## 🗺️ Mapa do módulo

```mermaid
flowchart TD
    A["🐳 Container<br/>imagem · Dockerfile"] --> B["🏗️ Cluster<br/>control plane · workers"]
    B --> C["📄 Manifestos<br/>modelo declarativo"]
    C --> D["📦 Pod<br/>unidade básica"]
    D --> E["🔁 Deployment<br/>réplicas · recursos"]
    E --> F["🌐 Service<br/>acesso estável"]

    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style B fill:#ffedd5,stroke:#f97316,color:#000
    style C fill:#fae8ff,stroke:#d946ef,color:#000
    style D fill:#dbeafe,stroke:#3b82f6,color:#000
    style E fill:#dcfce7,stroke:#22c55e,color:#000
    style F fill:#fef9c3,stroke:#eab308,color:#000
```

---

## 1. 🐳 Containers

**O que é:** um processo **isolado** que carrega a aplicação junto com suas dependências. Diferente de uma máquina virtual, não tem um sistema operacional completo próprio: **compartilha o kernel** do host, por isso é leve e inicia rápido.

### Imagem × Container

| Conceito | Ideia | Analogia |
|----------|-------|----------|
| **Imagem** | Pacote **imutável** com tudo que a aplicação precisa | A receita / a classe |
| **Container** | Uma **execução** da imagem | O bolo / o objeto |
| **Registry** | Repositório onde as imagens são guardadas e distribuídas | A biblioteca de receitas |

### Dockerfile
Arquivo que descreve **como construir** uma imagem, passo a passo:

| Instrução | Função |
|-----------|--------|
| `FROM` | Imagem base de partida |
| `RUN` | Executa um comando **durante a construção** |
| `COPY` | Copia arquivos para dentro da imagem |
| `EXPOSE` | **Documenta** a porta usada pela aplicação |
| `CMD` | Processo executado quando o container inicia |

```mermaid
flowchart LR
    D["Dockerfile"] -->|build| I["Imagem"] -->|run| C["Container"]
    I -->|push / pull| R["Registry"]
```

**Pontos-chave**
- Cada instrução gera uma **camada**; camadas são reaproveitadas entre construções.
- `EXPOSE` **não publica** a porta. Quem faz isso é a configuração na hora de executar.
- O container vive enquanto o processo principal viver. Por isso servidores rodam em **primeiro plano**.
- Imagens pequenas (ex.: variantes *alpine*) baixam mais rápido e têm menos superfície de ataque.

---

## 2. 🏗️ Kubernetes e o cluster

**O problema:** rodar um container é fácil. Rodar muitos, em várias máquinas, recuperando falhas, escalando e atualizando, não é. O Kubernetes é um **orquestrador** que automatiza isso.

### Arquitetura

| Parte | Componente | Função |
|-------|-----------|--------|
| **Control plane** (o cérebro) | **API Server** | Porta de entrada de todas as operações |
| | **etcd** | Banco que guarda o estado do cluster |
| | **Scheduler** | Decide em qual node cada Pod roda |
| | **Controller Manager** | Mantém o estado real igual ao desejado |
| **Worker node** (os músculos) | **kubelet** | Agente que garante que os containers do node estão rodando |
| | **kube-proxy** | Cuida das regras de rede dos Services |
| | **Container runtime** | Executa os containers |

```mermaid
flowchart LR
    U["kubectl"] --> API["API Server<br/>(control plane)"]
    API --> W1["Worker 1"]
    API --> W2["Worker 2"]
    API --> W3["Worker 3"]
```

### Cluster local (Kind)
- **Kind** (*Kubernetes in Docker*) cria um cluster em que **cada node é um container** Docker.
- Ideal para **estudo e testes**, não para produção.
- A topologia (quantos nodes, quais papéis, qual versão) é descrita em um arquivo de configuração.
- Como os nodes são containers, para acessar uma porta deles a partir da máquina local é preciso **mapeá-la** na criação do cluster.

---

## 3. 📄 Modelo declarativo e manifestos

Em vez de dizer **como fazer** (imperativo), você declara **o que quer** (declarativo). O Kubernetes trabalha continuamente para chegar lá e permanecer lá (*reconciliation loop*).

Um manifesto (YAML) tem quatro partes principais:

| Campo | Responde a… |
|-------|-------------|
| `apiVersion` | Qual versão da API define este objeto? |
| `kind` | Que tipo de objeto é? |
| `metadata` | Como ele se chama e como é identificado? |
| `spec` | Qual o **estado desejado**? |

### Labels e selectors
- **Label:** etiqueta chave-valor colada em um objeto.
- **Selector:** filtro que encontra objetos por suas labels.
- É assim que os recursos se conectam **sem depender de nomes ou IPs**.

---

## 4. 📦 Pod

**O que é:** a **menor unidade** que o Kubernetes cria e gerencia. Envolve um ou mais containers que compartilham rede e volumes.

**Pontos-chave**
- Na maioria dos casos, **um Pod = um container** de aplicação.
- Pods são **efêmeros**: um Pod solto que é apagado ou perde o node **não é recriado**.
- O IP do Pod muda a cada recriação.

---

## 5. 🔁 Deployment

Um **controlador** que mantém um número desejado de Pods iguais.

```mermaid
flowchart TD
    D["Deployment<br/>(versão e atualizações)"] --> R["ReplicaSet<br/>(quantidade)"]
    R --> P1["Pod"]
    R --> P2["Pod"]
    R --> P3["Pod"]
```

| Elemento | Ideia |
|----------|-------|
| **replicas** | Quantos Pods devem existir |
| **selector** | Quais Pods pertencem a este Deployment |
| **template** | O molde usado para criar novos Pods |

> 💡 As labels do **template** precisam corresponder ao **selector**. Sem isso o Deployment é rejeitado.

**O que ele entrega:** auto-recuperação, escala horizontal, atualização gradual e rollback.

### Requests e Limits (recursos)
- **Requests:** quantidade **reservada** — o scheduler usa isso para decidir onde o Pod cabe.
- **Limits:** teto **máximo** de uso.
  - Passar do limite de **CPU** → o container é desacelerado (*throttled*).
  - Passar do limite de **memória** → o container é morto (**OOMKilled**).

**Unidades:** CPU em *millicores* (`1000m` = 1 núcleo); memória em `Mi` / `Gi`.

---

## 6. 🌐 Service

**O problema:** os IPs dos Pods mudam. O **Service** fornece um **IP e um nome DNS estáveis** na frente deles, escolhidos por **selector**, e **balanceia** o tráfego.

| Tipo | Quem acessa | Como funciona |
|------|-------------|---------------|
| **ClusterIP** (padrão) | Só dentro do cluster | IP virtual interno |
| **NodePort** | Fora do cluster | Abre uma **porta fixa em todos os nodes** (faixa 30000–32767) |
| **LoadBalancer** | Internet | Pede um balanceador ao provedor de nuvem |

### As três portas

| Porta | Onde fica |
|-------|-----------|
| **port** | No Service |
| **targetPort** | No container |
| **nodePort** | No node (acesso externo) |

```mermaid
flowchart LR
    U["Cliente"] -->|nodePort| N["Node"] --> S["Service<br/>(port)"] -->|targetPort| P["Pods"]
```

---

## 🧠 Resumo final

| Conceito | Resolve o problema de… |
|----------|------------------------|
| **Imagem / Dockerfile** | Empacotar a aplicação de forma reproduzível |
| **Container** | Rodar isolado e leve |
| **Kubernetes** | Orquestrar muitos containers em várias máquinas |
| **Kind** | Ter um cluster local para aprender |
| **Manifesto** | Declarar o estado desejado |
| **Labels / Selectors** | Conectar recursos entre si |
| **Pod** | Unidade mínima de execução |
| **Deployment** | Manter N réplicas vivas e atualizáveis |
| **Requests / Limits** | Controlar o consumo de recursos |
| **Service** | Endereço estável + balanceamento entre Pods |
