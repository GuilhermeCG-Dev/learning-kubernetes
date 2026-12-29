# 📘 Módulo 2 — Resumo teórico

> Conceitos fundamentais para rodar, expor e configurar aplicações no Kubernetes.
> Foco na **ideia por trás de cada recurso**, não nos comandos ou nomes usados na prática.

---

## 🗺️ Mapa do módulo

```mermaid
flowchart TD
    A["📦 Pod<br/>unidade básica"] --> B["🔁 Workloads<br/>Deployment · DaemonSet"]
    B --> C["🌐 Rede<br/>Service · Ingress · Gateway API"]
    B --> D["⚙️ Configuração<br/>ConfigMap · Secret"]
    B --> E["❤️ Saúde<br/>Probes"]
    B --> F["📍 Agendamento<br/>nodeSelector · Taints/Tolerations"]

    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style B fill:#dcfce7,stroke:#22c55e,color:#000
    style C fill:#fef9c3,stroke:#eab308,color:#000
    style D fill:#fae8ff,stroke:#d946ef,color:#000
    style E fill:#fee2e2,stroke:#ef4444,color:#000
    style F fill:#ffedd5,stroke:#f97316,color:#000
```

---

## 1. 📦 Pod

**O que é:** a **menor unidade** que o Kubernetes cria e gerencia. Um Pod envolve um ou mais containers que **compartilham** rede (mesmo IP e portas) e volumes.

**Pontos-chave**
- Containers do mesmo Pod rodam juntos, no mesmo node, e se enxergam via `localhost`.
- Pods são **efêmeros**: se morrem, não voltam sozinhos. Por isso quase nunca criamos Pods soltos em produção (usamos Deployments etc.).
- O IP do Pod muda a cada recriação.

### Padrões com múltiplos containers

| Padrão | Ideia | Exemplo de uso |
|--------|-------|----------------|
| **Container único** | Um Pod, uma aplicação | Caso mais comum |
| **Sidecar** | Container auxiliar que roda **junto** da aplicação durante toda a vida do Pod | Coleta de logs, proxy, sincronização de arquivos |
| **Init container** | Roda **antes** da aplicação, em sequência, e precisa **terminar com sucesso** para o app iniciar | Esperar dependência (banco), preparar arquivos, rodar migração |

```mermaid
flowchart LR
    I["Init containers<br/>(um por vez, até concluir)"] --> M["Containers da aplicação<br/>(app + sidecars em paralelo)"]
```

---

## 2. 🔁 Controladores de carga (Workloads)

Pods soltos não se recuperam. **Controladores** observam o estado desejado e trabalham para que a realidade o iguale (*reconciliation loop*).

### Deployment
- Mantém um **número desejado de réplicas** de um Pod (via ReplicaSet).
- Se um Pod morre, outro é criado. Se o node cai, os Pods são recriados em outro.
- Gerencia **atualizações** de versão sem derrubar a aplicação.

**Estratégia RollingUpdate** — troca gradual de versão:

| Parâmetro | Significado |
|-----------|-------------|
| `maxSurge` | Quantos Pods **a mais** que o desejado podem existir durante a atualização |
| `maxUnavailable` | Quantos Pods **a menos** podem ficar indisponíveis |

> 💡 Com `maxUnavailable: 0`, o Kubernetes só remove um Pod antigo depois que o novo estiver pronto → **zero downtime**.

Se algo der errado, é possível fazer **rollback** para a revisão anterior.

### DaemonSet
- Garante **um Pod por node** (ou por um subconjunto de nodes).
- Quando um node novo entra no cluster, o Pod é criado nele automaticamente.
- Usos típicos: agentes de **log**, **monitoramento**, plugins de **rede** e **armazenamento** — tudo que precisa existir em *cada* máquina.

| | Deployment | DaemonSet |
|---|-----------|-----------|
| Quantidade | Número fixo de réplicas | 1 por node |
| Foco | Aplicações (stateless) | Serviços de infraestrutura do node |

### Requests e Limits (recursos)
- **Requests:** quantidade **garantida** — o scheduler usa isso para decidir onde o Pod cabe.
- **Limits:** teto **máximo** de uso.
  - Passar do limite de **CPU** → o container é *throttled* (desacelerado).
  - Passar do limite de **memória** → o container é morto (**OOMKilled**).

---

## 3. 🌐 Rede e exposição

O problema: Pods têm IPs que mudam o tempo todo. Como alguém encontra a aplicação de forma estável?

### Service
Fornece um **IP e um nome DNS estáveis** na frente de um conjunto de Pods, escolhidos por **labels** (*selector*). Também faz **balanceamento de carga** entre eles.

| Tipo | Quem acessa | Como funciona |
|------|-------------|---------------|
| **ClusterIP** (padrão) | Só **dentro** do cluster | IP virtual interno |
| **NodePort** | Fora do cluster | Abre uma **porta fixa em todos os nodes** (faixa 30000–32767) |
| **LoadBalancer** | Internet | Pede um balanceador ao provedor de nuvem |

```mermaid
flowchart LR
    U["Cliente"] --> S["Service<br/>(IP estável)"]
    S --> P1["Pod 1"]
    S --> P2["Pod 2"]
    S --> P3["Pod 3"]
```

> 💡 Três portas diferentes: **port** (a do Service), **targetPort** (a do container) e **nodePort** (a aberta no node).

### Ingress
- Service LoadBalancer cria **um balanceador por serviço** (caro). O Ingress resolve isso: **um único ponto de entrada HTTP/HTTPS** que roteia para vários Services.
- Roteia por **caminho** (`/api`, `/web`) ou por **host** (`app.exemplo.com`).
- Precisa de um **Ingress Controller** instalado (ex.: NGINX). O recurso Ingress sozinho é só uma *regra*; o controller é quem a executa.

```mermaid
flowchart LR
    U["Cliente"] --> IC["Ingress Controller"]
    IC -->|/api| A["Service API"]
    IC -->|/web| W["Service Web"]
```

### Gateway API
É a **evolução do Ingress**, mais expressiva e padronizada. Separa responsabilidades em papéis:

| Recurso | Quem cuida | Função |
|---------|-----------|--------|
| **GatewayClass** | Provedor da infraestrutura | Define *qual implementação* cria os gateways |
| **Gateway** | Time de plataforma/infra | O ponto de entrada: portas, protocolos, quem pode se conectar |
| **HTTPRoute** | Time da aplicação | Regras de roteamento que apontam para os Services |

**Vantagens sobre o Ingress**
- Separação clara entre infra (Gateway) e app (Routes).
- Rotas podem viver em **namespaces diferentes** do Gateway (controlado por `allowedRoutes`).
- Suporta mais que HTTP (TCP, gRPC, TLS) e recursos nativos como divisão de tráfego, sem depender de *annotations* específicas de cada controller.

### Expondo um cluster local na internet (ngrok)
- Cluster local (ex.: Kind) não é acessível de fora. Um **túnel** (ngrok) cria uma ponte segura entre uma URL pública e o `localhost`.
- Útil para **demonstrações e testes**, não para produção.

---

## 4. ⚙️ Configuração: ConfigMap e Secret

Princípio: **separe configuração do código/imagem**. A mesma imagem roda em dev, homologação e produção mudando só a configuração.

| | ConfigMap | Secret |
|---|-----------|--------|
| Para quê | Configuração **não sensível** | Dados **sensíveis** (senhas, tokens, chaves) |
| Formato | Pares chave-valor / arquivos | Pares chave-valor, valores em **base64** |

> ⚠️ **base64 NÃO é criptografia** — é só codificação, qualquer um decodifica. A proteção real vem de: controle de acesso (RBAC), criptografia em repouso no etcd e/ou gerenciadores externos de segredos.

**Formas de consumir dentro do Pod**
1. **Variáveis de ambiente** — todas as chaves de uma vez, ou uma chave específica.
2. **Volume montado** — cada chave vira um **arquivo** (bom para arquivos de configuração inteiros; atualiza sem recriar o Pod, ao contrário das variáveis de ambiente).

---

## 5. ❤️ Health checks (Probes)

O Kubernetes só sabe que o *processo* está rodando — não se a aplicação está **funcionando de verdade**. As probes ensinam isso a ele.

| Probe | Pergunta | Se falhar |
|-------|----------|-----------|
| **Liveness** | "Está vivo ou travado?" | Container é **reiniciado** |
| **Readiness** | "Pode receber tráfego?" | Pod é **removido do Service** (sem reiniciar) |
| **Startup** | "Já terminou de iniciar?" | Segura as outras probes até a app subir (apps lentas) |

**Mecanismos de verificação:** requisição **HTTP**, conexão **TCP** ou **comando** executado dentro do container.

**Parâmetros comuns**
- `initialDelaySeconds` → espera antes da primeira checagem
- `periodSeconds` → intervalo entre checagens
- `timeoutSeconds` → tempo máximo para responder
- `failureThreshold` → falhas consecutivas até considerar com problema
- `successThreshold` → sucessos consecutivos para considerar saudável de novo

> 💡 **Liveness × Readiness:** uma app pode estar *viva* mas *não pronta* (carregando cache, aguardando banco). Reiniciar não ajudaria — só tirar do tráfego por um tempo.

---

## 6. 📍 Agendamento (kube-scheduler)

O **scheduler** decide **em qual node** cada Pod vai rodar, avaliando recursos disponíveis (requests) e regras de posicionamento.

```mermaid
flowchart LR
    P["Pod novo<br/>(sem node)"] --> F["1. Filtrar<br/>nodes que servem"] --> S["2. Pontuar<br/>os que sobraram"] --> B["3. Escolher<br/>o melhor"]
```

### Atraindo Pods para certos nodes — `nodeSelector`
- O Pod diz: "só rodo em nodes que tenham **esta label**".
- Simples e direto: o Pod **escolhe** o node. Se nenhum node tiver a label, o Pod fica `Pending`.

### Repelindo Pods de certos nodes — Taints e Tolerations
- **Taint** (no **node**): "não aceito Pods, a menos que tolerem esta marca".
- **Toleration** (no **Pod**): "aceito conviver com esta marca".

| Conceito | Fica em | Ideia |
|----------|---------|-------|
| **nodeSelector** | Pod | "Quero ir **para** nodes assim" |
| **Taint** | Node | "**Afasto** quem não for autorizado" |
| **Toleration** | Pod | "Posso ir para nodes com essa marca" |

**Efeitos do taint**
- `NoSchedule` → não agenda novos Pods (os existentes ficam)
- `PreferNoSchedule` → evita, mas não proíbe
- `NoExecute` → não agenda **e expulsa** os Pods já em execução

> ⚠️ **Toleration só *permite*, não *obriga*.** Um Pod com toleration *pode* ir ao node marcado, mas também pode ir a qualquer outro. Para *garantir* que vá ao node dedicado, combine **toleration + nodeSelector** (ou affinity).

---

## 🧠 Resumo final

| Recurso | Resolve o problema de… |
|---------|------------------------|
| **Pod** | Rodar containers juntos (rede/volumes compartilhados) |
| **Init / Sidecar** | Preparar antes · ajudar durante a execução |
| **Deployment** | Manter N réplicas e atualizar sem downtime |
| **DaemonSet** | Ter um agente em cada node |
| **Service** | Endereço estável + balanceamento entre Pods |
| **Ingress** | Um ponto de entrada HTTP para vários Services |
| **Gateway API** | Roteamento moderno, com papéis separados |
| **ConfigMap / Secret** | Tirar configuração de dentro da imagem |
| **Probes** | Saber se a app está viva e pronta |
| **nodeSelector / Taints** | Controlar *onde* os Pods rodam |
