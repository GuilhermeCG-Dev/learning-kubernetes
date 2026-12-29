# PDB

PDB significa Pod Disruption Budget. Ele serve para definir o número mínimo de pods que uma aplicação precisa ter em execução. Isso garante que, no mínimo, um determinado número de réplicas dessa aplicação esteja sempre ativo. O Kubernetes monitora essa configuração e orquestra o cluster para manter esse número de pods em execução.

Quando falamos de QoS (Quality of service) no Kubernetes, existem três categorias principais:
- Best Effort: Se não configurarmos Requests e Limits, os pods serão os primeiros a serem eliminados em caso de drain ou remoção de nós.
- Burstable: Pods com Requests mais baixos e Limits mais altos. Por exemplo, configuramos 128 MB de memória para Request e 256 MB para Limit. Esses pods são os segundos a serem eliminados. Essa configuração é comum em ambientes de produção, pois permite escalabilidade e gestão de recursos.
- Guaranteed: Pods com Requests e Limits iguais, por exemplo, 256 MB para ambos. Esses pods têm a máxima prioridade e são os últimos a serem eliminados. Recomenda-se essa configuração em ambientes produtivos para garantir que a aplicação tenha os recursos necessários para funcionar.
