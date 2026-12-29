# 📘 Módulo 3 — Resumo teórico

> Armazenamento e configuração: como dar dados e arquivos a uma aplicação no Kubernetes.
> Foco na **ideia por trás de cada recurso**, não nos comandos ou nomes usados na prática.

---

## 🗺️ Mapa do módulo

```mermaid
flowchart TD
    A["💾 Volumes<br/>o problema dos dados"] --> B["⏳ emptyDir<br/>temporário"]
    A --> C["⚙️ ConfigMap<br/>configuração"]
    A --> D["🗄️ Persistência<br/>PV · PVC · StorageClass"]

    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style B fill:#ffedd5,stroke:#f97316,color:#000
    style C fill:#fae8ff,stroke:#d946ef,color:#000
    style D fill:#dcfce7,stroke:#22c55e,color:#000
```

---

## 1. 💾 Por que volumes?

O sistema de arquivos de um container é **descartável**: se o container reinicia, o que foi gravado nele se perde. Além disso, um container não enxerga os arquivos de outro.

Um **volume** resolve os dois problemas: é um diretório que o Pod declara e que os containers **montam** onde precisarem.

| Parte | Onde é declarada | Responde a… |
|-------|------------------|-------------|
| `volumes` | No Pod | **Qual** armazenamento existe? |
| `volumeMounts` | Em cada container | **Onde** ele aparece dentro do container? |

> 💡 O **tipo** do volume define quanto tempo os dados duram.

---

## 2. ⏳ emptyDir

Diretório que nasce **vazio** quando o Pod é criado em um node e vive **enquanto o Pod existir**.

```mermaid
flowchart LR
    subgraph Pod
        W["Container que escreve"] --> V[("emptyDir")]
        V --> R["Container que lê"]
    end
```

**Pontos-chave**
- Sobrevive ao **reinício do container**, mas **não** à remoção do Pod.
- Serve para **compartilhar arquivos** entre containers do mesmo Pod.
- Usos típicos: cache, arquivos temporários, troca de dados com um *sidecar*.
- Containers do mesmo Pod iniciam **em paralelo**, sem ordem garantida. Se um depende do outro, use um *init container* ou faça o leitor esperar o dado existir.

---

## 3. ⚙️ ConfigMap

Guarda configuração **não sensível** fora da imagem. A mesma imagem roda em vários ambientes mudando só o ConfigMap.

Aceita dois formatos de conteúdo:
- **Chave-valor simples** (ex.: ambiente, nível de log)
- **Arquivos inteiros** (ex.: configuração de um servidor web)

### Formas de consumir

| Forma | Como chega ao container | Atualiza sem recriar o Pod? |
|-------|-------------------------|-----------------------------|
| **Variável de ambiente** | Uma chave específica ou todas de uma vez | Não |
| **Volume montado** | Cada chave vira um **arquivo** | Sim, após um intervalo (exceto com `subPath`) |

> 💡 Atualizar o arquivo não significa que a aplicação vai **relê-lo**. Muitas precisam de *reload* ou reinício.

> ⚠️ Para senhas e tokens, use **Secret**.
>
> **Secret** é o recurso feito para guardar **dados sensíveis** (senhas, tokens, chaves). É consumido como o ConfigMap (variável de ambiente ou volume), mas os valores ficam em **base64**, que é apenas codificação, **não criptografia**. A proteção real vem do controle de acesso (RBAC) e da criptografia em repouso no etcd.

---

## 4. 🗄️ Armazenamento persistente

Para dados que precisam **sobreviver ao Pod** (bancos de dados, uploads), o Kubernetes separa **quem oferece** o armazenamento de **quem o consome**.

| Recurso | Quem cuida | Ideia |
|---------|-----------|-------|
| **PersistentVolume (PV)** | Administrador do cluster | Um pedaço de armazenamento **disponível** |
| **PersistentVolumeClaim (PVC)** | Time da aplicação | Um **pedido** de armazenamento |
| **StorageClass** | Administrador / provedor | A **categoria** do armazenamento, que pode criar PVs automaticamente |

```mermaid
flowchart LR
    P["Pod"] -->|usa| C["PVC<br/>(pedido)"] -->|vinculado a| V["PV<br/>(oferta)"] --> D[("Disco real")]
```

O Pod conhece apenas o **PVC**. Assim, o manifesto da aplicação não depende de onde o disco está.

### Vínculo (binding)
O PVC só se liga a um PV compatível:
- mesma **StorageClass**
- **modo de acesso** atendido
- **capacidade** igual ou maior que a pedida

> 💡 O vínculo é **um para um**. Se o PVC pede menos do que o PV oferece, ele fica com o PV inteiro. Sem PV compatível, o PVC fica `Pending`.

### Provisionamento

| Tipo | Como funciona |
|------|---------------|
| **Estático** | O administrador cria os PVs antes |
| **Dinâmico** | A StorageClass cria o PV quando surge um PVC |

### Modos de acesso

| Modo | Significado |
|------|-------------|
| **ReadWriteOnce** | Leitura e escrita por **um node** (vários Pods desse node podem usar) |
| **ReadOnlyMany** | Somente leitura por vários nodes |
| **ReadWriteMany** | Leitura e escrita por vários nodes |
| **ReadWriteOncePod** | Leitura e escrita por **um único Pod** |

O modo disponível depende do tipo de armazenamento.

### Política de retenção (quando o PVC é apagado)

| Política | Efeito |
|----------|--------|
| **Retain** | PV e dados são mantidos. O PV fica `Released` e precisa de ação manual para ser reutilizado |
| **Delete** | PV e armazenamento são removidos |

### ⚠️ Sobre o hostPath
Usa um diretório **do próprio node**. Serve para estudo, mas não para produção: se o Pod for para outro node, os dados não vão junto, e há riscos de segurança. No **Kind**, o "node" é um container, então o diretório fica dentro dele e some se o cluster for apagado.

---

## 🧠 Resumo final

| Recurso | Resolve o problema de… |
|---------|------------------------|
| **Volume** | Guardar e compartilhar arquivos fora do container |
| **emptyDir** | Compartilhar dados temporários dentro do Pod |
| **ConfigMap** | Tirar configuração de dentro da imagem |
| **PV** | Representar o armazenamento disponível |
| **PVC** | Pedir armazenamento sem conhecer os detalhes |
| **StorageClass** | Classificar e provisionar volumes |
| **Retain / Delete** | Decidir o destino dos dados |
