# 📘 Módulo 5 — Resumo teórico

> Segurança: quem pode acessar o cluster, o que pode fazer e com quais privilégios os Pods rodam.
> Foco na **ideia por trás de cada recurso**, não nos comandos ou nomes usados na prática.

---

## 🗺️ Mapa do módulo

```mermaid
flowchart LR
    R["Requisição"] --> A["🪪 Autenticação<br/>quem é você?"]
    A --> Z["🔑 Autorização<br/>pode fazer isso?"]
    Z --> C["🚦 Admission<br/>o recurso é aceitável?"]
    C --> E[("etcd")]

    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style Z fill:#dcfce7,stroke:#22c55e,color:#000
    style C fill:#fae8ff,stroke:#d946ef,color:#000
```

Depois de o Pod criado, entram o **SecurityContext** (privilégios) e a **NetworkPolicy** (rede).

---

## 1. 🪪 Autenticação

O Kubernetes **não tem cadastro de usuários**: ele confia em identidades emitidas por fontes externas, como certificados, tokens ou um provedor **OIDC**.

O **kubeconfig** reúne o necessário para o acesso:

| Seção | Guarda |
|-------|--------|
| **clusters** | Onde conectar |
| **users** | Com quais credenciais |
| **contexts** | A combinação de cluster e usuário em uso |

### Usuário × ServiceAccount

| | Usuário | ServiceAccount |
|---|---------|----------------|
| Representa | Uma pessoa | Uma aplicação (Pod) |
| Existe como objeto no cluster? | Não | Sim, em um namespace |

- Cada namespace tem um ServiceAccount padrão.
- O Pod recebe um **token** para se identificar na API. Se não precisa da API, desative a montagem do token.

---

## 2. 🔑 Autorização (RBAC)

Permissões são separadas em **o que** pode ser feito e **quem** pode fazer.

| Recurso | Função | Alcance |
|---------|--------|---------|
| **Role** | Lista de permissões | Um namespace |
| **ClusterRole** | Lista de permissões | Cluster inteiro |
| **RoleBinding** | Entrega permissões a alguém | Um namespace |
| **ClusterRoleBinding** | Entrega permissões a alguém | Cluster inteiro |

**Pontos-chave**
- Tudo é **negado por padrão**. As regras só **somam** permissões; não existe regra de negação.
- Uma Role sem binding não faz nada.
- **Menor privilégio:** conceda somente o necessário.

---

## 3. 🚦 Admission Control

Etapa que intercepta a requisição **depois** de autorizada e **antes** de ser gravada. Pode **modificar** o recurso ou **recusá-lo**.

### Pod Security Admission (nativo)
Aplica níveis de segurança prontos a um namespace.

| Nível | Ideia |
|-------|-------|
| **Privileged** | Sem restrições |
| **Baseline** | Bloqueia os riscos mais óbvios |
| **Restricted** | O mais rígido |

| Modo | Ao encontrar uma violação |
|------|---------------------------|
| **enforce** | Rejeita o Pod |
| **audit** | Registra no log de auditoria |
| **warn** | Avisa o usuário |

### Kyverno (políticas como código)
Ferramenta externa para **regras próprias**, escritas em YAML.

| Tipo de regra | Faz |
|---------------|-----|
| **Validar** | Bloqueia o que não cumpre a regra |
| **Modificar** | Ajusta o recurso automaticamente |
| **Gerar** | Cria recursos derivados |

> 💡 Comece apenas **auditando** para medir o impacto, depois passe a **bloquear**.

---

## 4. 🔒 SecurityContext

Define com quais privilégios o Pod e seus containers rodam. O valor definido no **container** tem prioridade sobre o do Pod.

| Prática | Por quê |
|---------|---------|
| Não rodar como **root** | Reduz o estrago se a aplicação for invadida |
| Impedir **escalonamento de privilégios** | O processo não ganha mais poder depois de iniciado |
| Remover **capabilities** | Devolve só os poderes do Linux necessários |
| Sistema de arquivos **somente leitura** | Impede alterar a aplicação em execução |

> ⚠️ A imagem precisa ser preparada para isso. Muitas imagens oficiais esperam rodar como root.

---

## 5. 🛡️ Network Policy

É o "firewall" entre Pods. Por padrão, **todos falam com todos**.

| Conceito | Ideia |
|----------|-------|
| **Ingress** | Tráfego de entrada no Pod |
| **Egress** | Tráfego de saída do Pod |
| **podSelector** | Quais Pods a regra protege |

**Pontos-chave**
- Vale **por namespace**.
- Ao ser selecionado por uma regra, o Pod passa a aceitar **só o permitido** naquela direção.
- Estratégia recomendada: **bloquear tudo** e liberar caso a caso. Ao bloquear a saída, lembre-se de liberar o DNS.
- Depende do plugin de rede (**CNI**) para ser aplicada. Sem suporte, a regra é ignorada.

---

## 6. 🧰 Segurança em camadas

Nenhuma ferramenta resolve tudo sozinha.

| Fase | Pergunta | Exemplos |
|------|----------|----------|
| **Prevenção** | Há falhas antes do deploy? | Trivy, kubescape |
| **Proteção** | O que o cluster permite? | RBAC, SecurityContext, NetworkPolicy, Kyverno |
| **Detecção** | Há algo suspeito rodando? | Falco |

> 💡 **Shift-left:** quanto antes o problema é encontrado, mais barato é corrigir.

---

## 🧠 Resumo final

| Recurso | Resolve o problema de… |
|---------|------------------------|
| **Kubeconfig** | Saber como e com quem acessar o cluster |
| **ServiceAccount** | Dar identidade a uma aplicação |
| **RBAC** | Limitar o que cada identidade faz |
| **Pod Security Admission** | Exigir um nível mínimo de segurança |
| **Kyverno** | Aplicar regras próprias automaticamente |
| **SecurityContext** | Reduzir privilégios dos containers |
| **NetworkPolicy** | Controlar quem conversa com quem |
