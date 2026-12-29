# PDB (Pod Disruption Budget)

## O que é

**PDB** significa **Pod Disruption Budget**. Ele serve para definir o **número mínimo de pods** que uma aplicação precisa ter em execução.

- Isso garante que, no mínimo, um determinado número de réplicas dessa aplicação esteja **sempre ativo**.
- O Kubernetes monitora essa configuração e orquestra o cluster para manter esse número de pods em execução.

> ⚠️ **Atenção:** o PDB só limita **interrupções voluntárias** (ex.: *drain*). Ele não protege contra falhas de um node nem recria pods.

## QoS (Quality of Service)

Quando falamos de QoS no Kubernetes, existem **três categorias principais**, definidas pela forma como configuramos `Requests` e `Limits`:

| Categoria       | Configuração                            | Ordem de eliminação           |
|-----------------|-----------------------------------------|-------------------------------|
| **Best Effort** | Sem `Requests` e `Limits`               | Primeiros a serem eliminados  |
| **Burstable**   | `Requests` mais baixos que os `Limits`  | Segundos a serem eliminados   |
| **Guaranteed**  | `Requests` iguais aos `Limits`          | Últimos a serem eliminados    |

### Best Effort

Se não configurarmos `Requests` e `Limits`, os pods serão os **primeiros a serem eliminados** quando faltar recurso no node.

### Burstable

Pods com `Requests` mais baixos e `Limits` mais altos. Esses pods são os **segundos a serem eliminados**.

Por exemplo, configuramos 128 MB de memória para `Request` e 256 MB para `Limit`:

```yaml
resources:
  requests:
    memory: "128Mi"
  limits:
    memory: "256Mi"
```

> Essa configuração é comum em ambientes de produção, pois permite escalabilidade e gestão de recursos.

### Guaranteed

Pods com `Requests` e `Limits` iguais. Esses pods têm a **máxima prioridade** e são os **últimos a serem eliminados**.

Por exemplo, 256 MB para ambos:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "200m"
  limits:
    memory: "256Mi"
    cpu: "200m"
```

> Para o Pod ser classificado como Guaranteed, **CPU e memória** precisam ter `Requests` iguais aos `Limits`, em todos os containers. O valor de CPU acima é apenas ilustrativo.

> Recomenda-se essa configuração em ambientes produtivos para garantir que a aplicação tenha os recursos necessários para funcionar.

> ⚠️ **Atenção:** a ordem de eliminação por QoS vale para a **falta de recursos no node** (*node-pressure eviction*). Em um *drain* ou remoção de nó, todos os Pods do node são removidos, independentemente da categoria.

## Arquivos de exemplo

| Arquivo                                        | Conteúdo                                                              |
|------------------------------------------------|-----------------------------------------------------------------------|
| [`pdb.yaml`](./pdb.yaml)                       | `PodDisruptionBudget` `app-resiliente`, com `minAvailable: 2`         |
| [`deployment-pdb.yaml`](./deployment-pdb.yaml) | `Deployment` com 3 réplicas de nginx e o `Service` correspondente     |
