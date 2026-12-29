# VPA - Vertical Pod Autoescaler

## O que é

O VPA funciona de maneira **inversa do HPA**, pois **aumenta ou diminui a CPU e a memória dos Pods existentes**, ajustando suas solicitações de recursos (*requests*).

| Autoscaler | Tipo de escala | O que muda |
|---|---|---|
| HPA | Horizontal | A quantidade de Pods |
| VPA | Vertical | A CPU e a memória de cada Pod |

## Componentes principais

O VPA possui três componentes principais:

| Componente | Função |
|---|---|
| **Recommender** | Analisa o histórico de consumo e calcula recomendações. |
| **Updater** | Verifica se os Pods precisam ser atualizados. |
| **Admission Controller** | Aplica as recomendações quando novos Pods são criados. |

## Instalação

### 1. Clonar o repositório

Para utilizá-lo, devemos clonar o repositório Git:

```bash
git clone https://github.com/kubernetes/autoscaler.git
```

### 2. Executar o script de instalação

Depois, executamos o arquivo `vpa.sh` no caminho abaixo:

```bash
cd autoscaler/vertical-pod-autoscaler/hack
./vpa-up.sh
```

> ⚠️ **Atenção:** o texto acima cita `vpa.sh`, mas o nome correto do script é `vpa-up.sh`.
