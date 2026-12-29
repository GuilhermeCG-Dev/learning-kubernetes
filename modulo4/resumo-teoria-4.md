# 📘 Módulo 4 — Resumo teórico

> Escalabilidade e disponibilidade: como a aplicação acompanha a demanda e sobrevive a interrupções.
> Foco na **ideia por trás de cada recurso**, não nos comandos ou nomes usados na prática.

---

## 🗺️ Mapa do módulo

```mermaid
flowchart TD
    A["📏 Requests e Limits<br/>a base de tudo"] --> B["📊 Métricas<br/>metrics-server"]
    B --> C["↔️ HPA<br/>mais ou menos Pods"]
    B --> D["↕️ VPA<br/>Pods maiores ou menores"]
    A --> E["🏷️ QoS<br/>quem sai primeiro"]
    E --> F["🛡️ PDB<br/>mínimo disponível"]

    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style B fill:#ffedd5,stroke:#f97316,color:#000
    style C fill:#dcfce7,stroke:#22c55e,color:#000
    style D fill:#dcfce7,stroke:#22c55e,color:#000
    style E fill:#fae8ff,stroke:#d946ef,color:#000
    style F fill:#fef9c3,stroke:#eab308,color:#000
```

---

## 1. 📊 Métricas

Para escalar, o cluster precisa **medir o consumo**. O **metrics-server** coleta o uso atual de CPU e memória de Pods e nodes e o disponibiliza pela API.

- Guarda só o **valor recente**, não o histórico. Monitoramento de longo prazo pede outra ferramenta.
- Sem ele, o autoscaling por CPU e memória não funciona.

---

## 2. ↔️ HPA (escala horizontal)

Ajusta a **quantidade de Pods** conforme uma métrica: sobe quando o uso aumenta e desce quando diminui.

**Como decide**

```
réplicas desejadas = arredonda para cima (réplicas atuais × uso atual / uso alvo)
```

**Pontos-chave**
- O percentual de uso é calculado sobre o **request**, não sobre o limit. Sem request, não há percentual.
- Sempre respeita um **mínimo** e um **máximo** de réplicas.
- Pequenas variações em torno do alvo são ignoradas (**tolerância**, 10% por padrão).
- A **janela de estabilização** evita que o número de Pods fique oscilando.
- Costuma-se **subir rápido** e **descer devagar**.

### KEDA
Estende a mesma ideia para **eventos externos**, como o tamanho de uma fila. Diferente do HPA comum, consegue reduzir a aplicação a **zero** Pods.

---

## 3. ↕️ VPA (escala vertical)

Ajusta os **requests de CPU e memória** dos Pods com base no consumo observado. Não muda a quantidade de Pods.

| Componente | Função |
|------------|--------|
| **Recommender** | Analisa o consumo e calcula recomendações |
| **Updater** | Identifica Pods que precisam ser atualizados |
| **Admission Controller** | Aplica as recomendações nos Pods novos |

**Pontos-chave**
- Pode apenas **recomendar** ou também **aplicar** as mudanças.
- Aplicar uma mudança pode exigir **recriar o Pod**.
- Não faz parte do Kubernetes padrão: precisa ser instalado.

| | HPA | VPA |
|---|-----|-----|
| Muda | Quantidade de Pods | Tamanho de cada Pod |
| Bom para | Aplicações que dividem a carga entre réplicas | Descobrir o tamanho certo, ou apps difíceis de replicar |

> ⚠️ Não use HPA e VPA sobre a **mesma métrica** (CPU ou memória): um interfere nas decisões do outro.

---

## 4. 🏷️ QoS (Quality of Service)

O Kubernetes classifica cada Pod conforme a configuração de requests e limits. Quando falta recurso no node, a classe influencia **quem é removido primeiro**.

| Classe | Configuração | Ordem de remoção |
|--------|--------------|------------------|
| **BestEffort** | Sem requests e limits | Primeiro |
| **Burstable** | Algum request ou limit, sem atender ao critério de Guaranteed | Depois |
| **Guaranteed** | Requests iguais aos limits, de CPU **e** memória, em todos os containers | Por último |

> 💡 A remoção por falta de recurso também considera a **prioridade** do Pod e quanto ele consome **acima do request**.

---

## 5. 🛡️ PDB (Pod Disruption Budget)

Define quantos Pods de uma aplicação precisam continuar disponíveis durante uma **interrupção voluntária**, como a manutenção de um node.

| Tipo de interrupção | Exemplo | O PDB protege? |
|---------------------|---------|----------------|
| **Voluntária** | Esvaziar um node (*drain*), atualizar o cluster | ✅ Sim |
| **Involuntária** | Node quebra, falta de recurso | ❌ Não |

**Pontos-chave**
- Pode ser definido por **mínimo disponível** ou **máximo indisponível**.
- **Não cria Pods**: quem mantém as réplicas é o Deployment.
- Um mínimo igual ao total de réplicas **trava** o *drain*.

---

## 🧠 Resumo final

| Recurso | Resolve o problema de… |
|---------|------------------------|
| **metrics-server** | Saber quanto os Pods consomem |
| **HPA** | Acompanhar a demanda com mais ou menos réplicas |
| **KEDA** | Escalar por eventos externos |
| **VPA** | Acertar o tamanho de cada Pod |
| **QoS** | Definir quem sai quando falta recurso |
| **PDB** | Manter a aplicação no ar durante manutenções |
