# 🛡️ Ferramentas de Segurança no Kubernetes

> Ferramentas para proteger **clusters** e **containers**.

**Ideia central:** segurança é feita em **camadas** — prevenção + proteção + detecção. Nenhuma ferramenta resolve tudo sozinha.

---

## 🧭 Visão geral: as 3 fases

```mermaid
flowchart LR
    A["🔍 PREVENÇÃO<br/>Antes do deploy<br/><br/>Trivy<br/>kubescape"]
    B["🔒 PROTEÇÃO<br/>No cluster<br/><br/>RBAC<br/>SecurityContext<br/>NetworkPolicy<br/>Kyverno"]
    C["👁️ DETECÇÃO<br/>Em runtime<br/><br/>Falco"]

    A --> B --> C

    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style B fill:#dcfce7,stroke:#22c55e,color:#000
    style C fill:#fee2e2,stroke:#ef4444,color:#000
```

| Fase | Quando acontece | O que faz | Ferramentas |
|------|-----------------|-----------|-------------|
| 🔍 **Prevenção** | Antes do deploy | Encontra problemas antes de chegarem ao cluster | Trivy, kubescape |
| 🔒 **Proteção** | Dentro do cluster | Limita o que pode ser feito e quem pode fazer | RBAC, SecurityContext, NetworkPolicy, Kyverno |
| 👁️ **Detecção** | Em runtime (rodando) | Percebe comportamento suspeito em tempo real | Falco |

---

## 🧰 As ferramentas

### 🔵 Trivy — Scan de vulnerabilidades em imagens

- **O que faz:** analisa imagens Docker procurando vulnerabilidades conhecidas (CVEs).
- **Quando usar:** antes do deploy (no build, no CI/CD).
- **Detalhes:** gratuito, open source, mantido pela **Aqua Security**.

```bash
trivy image nginx:latest
```

### 🔴 Falco — Monitoramento em runtime

- **O que faz:** observa o que acontece *dentro* dos containers enquanto rodam e alerta sobre atividade suspeita.
- **Quando usar:** com a aplicação já em produção.
- **Exemplos do que detecta:**
  - shell aberto dentro de um container (`kubectl exec`);
  - leitura de arquivos sensíveis (como `/etc/shadow`).

### 🟢 kubescape — Avaliação de segurança do cluster

- **O que faz:** avalia a segurança geral do cluster e compara com frameworks conhecidos (**NSA**, **CIS**).
- **Quando usar:** para auditar clusters existentes ou manifestos antes de aplicar.

```bash
kubescape scan
```

### 🟣 kube-bench — CIS Benchmark compliance

- **O que faz:** verifica se o cluster segue as recomendações do **CIS Kubernetes Benchmark**.
- **Quando usar:** auditorias e checagem de conformidade (compliance).

---

## 📌 Pontos de atenção

1. **Defense in Depth (defesa em profundidade)**
   Segurança em **MÚLTIPLAS camadas**. Se uma falhar, outra segura.

2. **3 fases**
   **Prevenção** (antes do deploy) → **Proteção** (no cluster) → **Detecção** (em runtime).

3. **Trivy**
   Scan de vulnerabilidades em imagens Docker. Gratuito, open source, by Aqua Security.

4. **Falco**
   Monitora atividade suspeita em runtime: shells abertas, leitura de arquivos sensíveis.

5. **kubescape**
   Avalia a segurança geral do cluster contra frameworks (NSA, CIS).

6. **Shift-Left** ⬅️
   Quanto **antes** encontrar o problema, **mais barato** é resolver.

---

## 🧠 Resumo rápido

| Ferramenta | Pergunta que responde | Fase |
|------------|----------------------|------|
| **Trivy** | "Minha imagem tem vulnerabilidades?" | Antes do deploy |
| **kubescape** | "Meu cluster está seguro segundo NSA/CIS?" | Antes / no cluster |
| **kube-bench** | "Meu cluster segue o CIS Benchmark?" | No cluster |
| **Falco** | "Alguém está fazendo algo suspeito agora?" | Runtime |

> 💡 **Lembre-se:** segurança é em camadas — **prevenção + proteção + detecção**.
