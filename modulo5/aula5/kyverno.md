## Kyverno - policy as code
- Kyverno = engine de políticas para K8s que usa YAML nativo (projeto CNCF).
- Admission Controller → intercepta requisições ANTES de salvar no etcd.
- VALIDATE = bloqueia recurso se não cumprir a regra (ex: exigir label, bloquear latest).
- MUTATE = modifica recurso automaticamente (ex: adicionar label padrão).
- GENERATE = cria recursos derivados automaticamente (ex: NetworkPolicy por cada - namespace).
- Comece com modo Audit para entender o impacto, depois migre para Enforce.

Obs: vale bastante a pena dar uma olhada na documentação do kyverno para entender melhor