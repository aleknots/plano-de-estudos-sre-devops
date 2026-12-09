# Plano de Estudos e Guia SRE/DevOps

Versão 2 (curso) · dezembro de 2026 · Laboratórios práticos: [gitops-lab](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/README.md), [infra-lab](https://github.com/aleknots/infra-lab), [cicd-lab](https://github.com/aleknots/kubernetes/blob/main/cicd-lab/README.md) e [lab AWS](https://github.com/aleknots/DevOps-SRE)

## Por onde começar

Quatro passos para começar hoje, sem ler o guia inteiro antes:

1. **Suba o laboratório.** Clone o repositório do gitops-lab e rode os scripts 00 a 03 (instalar as ferramentas, criar o cluster, instalar o Argo CD e entregar o controle ao Git). Detalhes em "Os laboratórios do curso", abaixo. Se algo falhar, anote o erro: troubleshooting também é estudo.
2. **Faça os três primeiros módulos de fundamentos.** F1 (YAML), F2 (JSON) e F3 (Bash). São curtos e destravam todo o resto.
3. **Crie o seu repositório de exercícios no GitHub.** Guarde lá os arquivos YAML, os scripts e os resumos que você escrever. Cada entrega do curso vai para esse repositório, por commit.
4. **Marque o primeiro item do checklist da Fase 1 e siga o mapa.** O curso é feito em ordem: cada fase usa o que as anteriores ensinaram.

## Para quem é este guia

Para quem vem de infraestrutura (VMware, Active Directory, datacenter, suporte ou NOC) e quer entrar ou se aprofundar em DevOps e SRE, e para quem já trabalha com nuvem e quer organizar a base. Não é preciso programar para começar: quase tudo aqui é uma versão "em código" ou "em nuvem" de algo que você já conhece de infra, e cada termo traz uma comparação com esse mundo.

**Pré-requisitos:** base de TI: saber o que é um servidor, uma rede e uma linha de comando. O resto o guia ensina, na ordem.

**Como usar:**

1. Siga as fases em ordem: cada fase destrava a seguinte. O mapa está na tabela abaixo.
2. Para cada seção, leia a teoria e faça a prática no laboratório indicado. Teoria sem laboratório não conta como feito.
3. Marque o tema como feito só quando conseguir **explicar com as próprias palavras para um colega**. No GitHub ou no VS Code, troque `[ ]` por `[x]` e faça commit: o histórico do Git vira o diário de estudo.
4. Cada fase termina com um critério de saída ("avance quando conseguir..."). Só passe para a próxima fase quando cumprir o critério.
5. Não tente cobrir tudo de uma vez: o plano é grande de propósito, para durar meses. Priorize o que o seu trabalho ou a vaga que você busca pede primeiro.
6. O guia é público e aberto: veja como sugerir temas e correções em "Como contribuir", no fechamento.

## Mapa do curso

| Fase | Tema | O que você aprende | Laboratório | Tempo sugerido |
| --- | --- | --- | --- | --- |
| 0 | Comece aqui | Para quem é o guia, como usar e o mapa dos laboratórios | Nenhum (só leitura e preparação) | 1 semana |
| 1 | Fundamentos | YAML, JSON, Bash, Git, redes, API e Python | gitops-lab: fundamentos F1 a F9 | 3 semanas |
| 2 | Containers e Kubernetes | Docker, Kubernetes, escalonamento, bancos de dados e plataformas | gitops-lab: módulos 1, 6, 7, 8, 11, 15 e 17 | 3 semanas |
| 3 | GitOps e esteira de CI/CD | Argo CD, Helm, Kustomize, esteira, GitLab CI e portais | gitops-lab: módulos 2 a 5, 10 e 14; cicd-lab | 4 semanas |
| 4 | Nuvem e infraestrutura como código | Terraform, Ansible, AWS, Azure e FinOps | infra-lab: guias 00 a 07; módulo 16 | 4 semanas |
| 5 | Observabilidade e SRE | Métricas, logs, traces, SLO, incidentes, chaos e plantão | kube-prometheus-stack; módulos 8 e 17 | 3 semanas |
| 6 | Segurança e DevSecOps | Identidade, segredos, TLS e segurança na esteira | módulos 9, 12 e 13; infra-lab: guias 08 e 10 | 3 semanas |
| 7 | Gestão de serviços, ITIL 4 e o dia a dia | ITIL 4, rotina do SRE e contexto dos clientes | módulo 17; Rundeck e Backstage | 2 semanas |
| 8 | Projeto final | O lab AWS completo, do zero ao destroy | lab AWS (DevOps-SRE) | 3 semanas |
| Depois do curso | Certificações | AWS Solutions Architect, AZ-104 e CKA | EKS Workshop e sandboxes | No seu ritmo |

**Opcional nas Fases 2, 3, 5 e 6:** fazer os módulos num cluster Kubernetes de 3 nós na Oracle Cloud, gratuito (Always Free), em vez do k3d do notebook. Veja "lab OCI" em "Os laboratórios do curso".

**Ritmo sugerido:** cerca de 5 horas por semana, num total de 26 semanas (cerca de 6 meses) até o projeto final. É uma sugestão, não uma obrigação: cada pessoa ajusta o ritmo à sua rotina. O que não muda é a ordem: cada fase prepara a próxima.

## Os laboratórios do curso

Os laboratórios são o coração deste guia: a teoria de cada fase tem uma prática num deles. A ordem de uso é: **gitops-lab, depois infra-lab, depois lab AWS**. O cicd-lab entra junto com a Fase 3. O lab OCI é opcional: um cluster na nuvem, sem custo, para quem quer praticar com vários nós.

| Laboratório | O que é | Quando começa |
| --- | --- | --- |
| gitops-lab | Kubernetes e GitOps no notebook (k3d, Argo CD, Helm, Kustomize, bancos de dados, Keycloak, esteira com Nexus e SonarQube) | Fase 1 (setup) e segue até a Fase 7 |
| infra-lab | Infraestrutura como código do jeito de empresa (Terraform com state remoto, Atlantis, Infracost, Ansible, duas stacks, proxy e cofre) | Fase 4 (guias 00 a 07) e Fase 6 (guias 08 e 10) |
| cicd-lab | Jira, Bitbucket e Bamboo locais, para praticar a esteira sem depender da nuvem | Fase 3 |
| lab AWS | O mesmo fluxo do gitops-lab, na nuvem de verdade (Terraform em 3 stacks, Ansible, K3s, Prometheus, Grafana, form-app e Graylog) | Fase 8 (projeto final) |
| lab OCI (opcional) | Cluster Kubernetes de 3 nós (kind) numa VM ARM gratuita da Oracle Cloud, criado só pelo GitHub Actions (Terraform em 3 stacks, Bastion, rede pública e privada) | Fases 2, 3, 5 e 6 (opcional) |

**Para subir o gitops-lab** (Fase 1):

```bash
git clone https://github.com/aleknots/kubernetes.git
cd kubernetes/gitops-lab

bash scripts/00-instalar-ferramentas.sh --freelens   # docker, kubectl, helm, k3d, argocd, pwsh, yq, freelens
bash scripts/01-criar-cluster.sh                      # cerca de 1 min
bash scripts/02-instalar-argocd.sh                    # cerca de 3 min, mostra a senha do admin
bash scripts/03-bootstrap-gitops.sh                   # entrega o controle ao Git
```

Pré-requisitos: Ubuntu (ou WSL2) com 8 GB de RAM (o lab base usa cerca de 3 GB). O Argo CD fica em http://argocd.localhost:8080. Para parar e voltar depois: `k3d cluster stop gitops-lab` e `k3d cluster start gitops-lab`. O roteiro completo está no [README do gitops-lab](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/README.md).

O [apêndice](#apêndice-mapa-teoria-e-prática) liga cada tema ao seu módulo de laboratório. Abaixo, o que cada laboratório ensina e como começar.

### gitops-lab: Kubernetes e GitOps no notebook

Repositório [`aleknots/kubernetes`](https://github.com/aleknots/kubernetes), pasta [`gitops-lab/`](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/README.md).

- **O que ensina:** Kubernetes e GitOps na prática: Argo CD, Helm, Kustomize, App of Apps e ApplicationSet, KEDA, códigos HTTP, CORS e CSP; depois bancos de dados no cluster, Secrets e TLS com cert-manager, Keycloak e SSO, a esteira com Nexus e SonarQube, Rancher e KubeSphere, rede e segurança na AWS em Terraform, e uma app de teste que mostra "Parabéns" ou uma tela de erro genérica. O fluxo é sempre o mesmo: você edita um YAML, faz `git push`, e o Argo CD deixa o cluster igual ao Git. Nada de `kubectl apply` nas aplicações.
- **Pré-requisitos:** Ubuntu (ou WSL2) com 8 GB de RAM, o lab base usa cerca de 3 GB. Docker, kubectl, Helm, k3d, Argo CD e as demais ferramentas são instaladas pelo script 00. Funciona atrás de proxy corporativo com inspeção TLS: os scripts detectam o `HTTPS_PROXY` e a CA da empresa sozinhos.
- **Como começar:** os quatro scripts de "Para subir o gitops-lab", acima. Depois, siga o roteiro: fundamentos F1 a F9, módulos 1 a 10 (Kubernetes e GitOps) e módulos 11 a 17 (ferramentas do dia a dia).
- **Cobre principalmente as seções:** 1, 2, 6, 9, 11, 12, 13, 14, 16, 20, 25, 26 e 27.
- **Validação:** roteiro de ponta a ponta rodado em 01/12/2026 e trilha 2 em 02/12/2026, num WSL2 com 6 GB de RAM atrás de proxy corporativo (detalhes no README do lab).

### infra-lab: infraestrutura como código do jeito de empresa

Repositório [`aleknots/infra-lab`](https://github.com/aleknots/infra-lab).

- **O que ensina:** Terraform com state remoto em PostgreSQL, **Atlantis** (o `plan` e o `apply` acontecem pelo pull request, ninguém aplica da própria máquina), **Infracost** (o custo na AWS comentado no PR), Ansible instalando tudo dentro das VMs, **OpenBao** como cofre (nenhuma senha no Git), `main` protegida, políticas OPA/Rego conferidas em todo plan e verificação de **drift** agendada. Duas stacks: Nginx + Squid → k3s + Argo CD → MongoDB; e Apache + PHP → MariaDB, com deploy pelo Jenkins. As "VMs" são containers com systemd e SSH (Ubuntu 24.04): para o Ansible e para você, comportam-se como servidores de verdade.
- **Pré-requisitos:** notebook com 8 GB de RAM e ~15 GB de disco; Linux, WSL2 ou macOS (OrbStack); Terraform ≥ 1.10, Git e Python 3. Chave gratuita do Infracost é opcional. Num notebook de 8 GB, suba uma stack por vez.
- **Como começar:** comece pelo [guia 00, ferramentas do zero](https://github.com/aleknots/infra-lab/blob/main/docs/00-ferramentas-do-zero.md), depois o [guia 01](https://github.com/aleknots/infra-lab/blob/main/docs/01-subir-o-laboratorio.md). Resumo dos primeiros passos:

  ```bash
  cp scripts/lab.env.example scripts/lab.env      # proxy/CA da empresa e chave do Infracost
  bash scripts/00-pre-requisitos.sh               # venv do Ansible, Infracost, chave SSH
  source scripts/ambiente.sh
  terraform -chdir=terraform/00-base init && terraform -chdir=terraform/00-base apply   # cria e abre o cofre
  ```

  Daqui em diante, infraestrutura só por PR: siga a [trilha DevOps/SRE](https://github.com/aleknots/infra-lab/blob/main/docs/trilha-devops-sre.md) e os guias 01 a 10.
- **Cobre principalmente as seções:** 5, 16, 19, 25 e 27.

### cicd-lab: Jira, Bitbucket e Bamboo locais

Dentro do repositório [`aleknots/kubernetes`](https://github.com/aleknots/kubernetes), pasta [`cicd-lab/`](https://github.com/aleknots/kubernetes/blob/main/cicd-lab/README.md). Sobe Jira, Bitbucket e Bamboo locais para praticar a esteira da seção 16 sem depender da nuvem, o complemento do módulo 14 do gitops-lab.

### Lab AWS (DevOps-SRE): o mesmo lab, na nuvem de verdade

Repositório [`aleknots/DevOps-SRE`](https://github.com/aleknots/DevOps-SRE).

- **O que ensina:** o mesmo fluxo do gitops-lab, mas na AWS: Terraform em 3 stacks (backend S3 do state, rede/VPC, EC2 + ALB + CloudWatch + Lambda scheduler), Ansible instalando Docker e um cluster K3s com Prometheus + Grafana, e duas aplicações publicadas no cluster: um formulário (Nginx + FastAPI + PostgreSQL) e o Graylog (MongoDB + OpenSearch).
- **Pré-requisitos:** conta AWS (gera custo), Terraform ≥ 1.0, Ansible ≥ 2.15, AWS CLI v2, kubectl e uma chave SSH `.pem` da EC2.
- **Como começar:** leia o [README do lab AWS](https://github.com/aleknots/DevOps-SRE). Para subir: `cd aws-lab/scripts && ./lab.sh deploy dev`; depois `ansible-playbook site.yml` na pasta `ansible`. Para destruir e não gerar custo: `./lab.sh destroy dev`, o guia traz os comandos para confirmar que não sobrou nada.
- **Custo:** cerca de US$ 60/mês com tudo ligado o mês inteiro; a Lambda scheduler desliga as EC2 fora do horário.
- **Atenção: lab validado, aguardando primeira execução:** as stacks passam em `terraform validate`, os playbooks em `--syntax-check` e os manifestos Kubernetes em `kubeconform`, mas o `apply` ainda não foi executado. Se você for a primeira pessoa a rodar, registre o resultado e, se algo quebrar, abra uma issue ou um PR (ver Como contribuir, no fechamento).
- **Cobre principalmente as seções:** 9, 12, 19, 20 e 22.

### Lab OCI (opcional): cluster Kubernetes de 3 nós na Oracle Cloud, sem custo

Repositório [`aleknots/oci`](https://github.com/aleknots/oci). Alternativa ao k3d do notebook para as fases que ganham com mais de um nó.

- **O que é:** uma VM ARM da camada **Always Free** da Oracle Cloud (`VM.Standard.A1.Flex`, 2 OCPUs e 12 GB) rodando um cluster **kind** com 1 control plane e 2 workers, numa sub-rede privada; um **Bastion** com IP público é a única porta de entrada (SSH). A VM liga às 08:30 e desliga às 18:30 sozinha.
- **O que ensina, além do cluster:** infraestrutura como código do jeito de empresa: Terraform em 3 stacks (bucket do state, rede e VMs), executado **só pela pipeline do GitHub Actions** (ninguém roda Terraform da própria máquina), segredos no GitHub, IAM com menor privilégio, tags de custo, rede pública e privada com NAT, e o acesso por túnel SSH no Bastion.
- **Por que usar:** com 3 nós dá para fazer o que um k3d de 1 nó não mostra: drenar um nó e ver os pods mudarem de lugar, PodDisruptionBudget, KEDA e Karpenter (simulado com KWOK) criando e removendo nós, e chaos engineering mais realista.
- **Pré-requisitos:** uma conta na Oracle Cloud (pede cartão para verificação, mas o Always Free não cobra), uma conta no GitHub e uma chave SSH. Não é preciso instalar Terraform nem a CLI da OCI.
- **Como começar:** faça um fork do repositório e siga o [passo a passo de criação do ambiente](https://github.com/aleknots/oci/blob/main/docs/00-do-zero.md): conta e região, usuário e política no IAM, secrets do GitHub e, pela pipeline, `remote-backend-stack`, depois `network-stack`, depois `main-stack`. Depois, [KEDA e Karpenter no cluster](https://github.com/aleknots/oci/blob/main/docs/01-keda-karpenter.md).
- **Onde ele serve no curso:**

  | Fase | No lab OCI |
  | --- | --- |
  | 2. Containers e Kubernetes | Sim, e melhor que no notebook: troubleshooting, KEDA e Karpenter com vários nós |
  | 3. GitOps e CI/CD | Em parte: Argo CD, Helm, Kustomize, Argo Rollouts e Linkerd, sim; Nexus e SonarQube, um de cada vez; o cicd-lab não cabe |
  | 4. Nuvem e IaC | O próprio lab OCI já é prática de Terraform por pipeline; o infra-lab fica no notebook |
  | 5. Observabilidade e SRE | Sim: kube-prometheus-stack (2 a 3 GB) e chaos engineering |
  | 6. Segurança | Sim: Vault, Keycloak, cert-manager, Trivy e Kyverno |

- **Limites:**
  - **12 GB de RAM no total:** depois do Docker e dos 3 nós sobram cerca de 9 a 10 GB. Suba um conjunto de ferramentas por vez.
  - **ARM (arm64):** toda imagem precisa ter variante `linux/arm64`. As ferramentas da CNCF costumam ter; confira as imagens corporativas antes (Atlassian, Nexus, SonarQube, Backstage).
  - **Sem acesso público:** cada tela (Argo CD, Grafana, Keycloak) é aberta por túnel SSH no Bastion ou `kubectl port-forward`. Os endereços `*.localhost:8080` do gitops-lab são do k3d no notebook: no lab OCI, comece no script 02 do gitops-lab e instale um ingress à parte.
  - **Falta de máquina ARM:** às vezes a Oracle não tem VM ARM livre na região (`Out of host capacity`). A pipeline consulta qual data center tem capacidade e tenta de novo sozinha; se não houver, rode mais tarde.
- **Custo:** zero dentro dos limites Always Free. O projeto tem uma trava que impede criar recursos pagos.

## Como funciona o progresso

O guia tem **107 itens de checklist**, no fim de cada fase. Em cada checklist, **Conceitos** lista o que você precisa saber explicar e **Prática no laboratório** lista o que precisa ter feito. Marque um item só quando conseguir explicar o tema com as próprias palavras para um colega, e faça commit da marcação: o histórico do Git vira o diário de estudo.

## Fase 1: Fundamentos (3 semanas, sugestão)

A base de tudo: terminal, redes, Git e as primeiras automações. Aqui você aprende a ler e escrever a infraestrutura como código, antes de subir qualquer cluster.

**Laboratório:** Setup do gitops-lab (scripts 00 a 03) e módulos F1 a F9.

## 1. Fundamentos

Nove temas que aparecem em todos os outros: estude estes primeiro. Cada um tem um módulo prático no laboratório, na pasta [`gitops-lab/modulos/fundamentos`](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/).

| Tema | O que é | Analogia com infra | Módulo |
| --- | --- | --- | --- |
| YAML | Formato de texto para dados estruturados, onde a indentação define a hierarquia. É a língua do Kubernetes, Argo CD, Ansible e pipelines | Um arquivo .ini com hierarquia | [F1](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F1-yaml.md) |
| JSON | Mesmos dados que o YAML, com `{}`, `[]` e aspas. É a língua das APIs e das saídas de `kubectl`, `aws` e `az` | O formato de troca entre sistemas | [F2](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F2-json.md) |
| Script Bash | Lista de comandos Linux num arquivo, com lógica (if, laços, funções) e um código de saída que diz se deu certo | Um `.bat`, só que muito mais poderoso | [F3](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F3-bash.md) |
| Script PowerShell | Shell da Microsoft, que roda também no Linux (`pwsh`). O pipeline carrega objetos, não texto | O que você já usa para AD e Windows | [F4](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F4-powershell.md) |
| Variáveis de ambiente | Pares `NOME=valor` que o sistema entrega ao programa ao iniciar. Permitem que a mesma imagem se comporte diferente em DEV e PRD | Parâmetros de um serviço do Windows | [F5](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F5-variaveis-de-ambiente.md) |
| Dockerfile | Receita em texto que gera uma imagem de container (`FROM`, `COPY`, `RUN`, `ENV`) | O roteiro de criação de um template de VM | [F6](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F6-dockerfile.md) |
| Build | Transformar código-fonte em artefato de forma automática e repetível: compilar (Maven/npm), gerar imagem (`docker build`) ou uma execução da pipeline de CI (build #152) | Gerar o template "golden" sempre do mesmo jeito | [F7](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F7-build.md) |
| API | O contrato pelo qual um sistema conversa com outro: método (GET, POST...) + URL + cabeçalhos (com o token) + corpo JSON, respondido com um código de status | O balcão de atendimento com formulário padronizado | [F8](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F8-api.md) |
| Endpoint | O endereço que atende uma chamada: uma rota de API, um `/healthz`, os pods atrás de um Service, o acesso privado a um serviço da nuvem (seção 26) | O ramal de um departamento, ou os membros de um pool do load balancer | [F9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F9-endpoint.md) |

Regra de ouro que liga tudo: **build uma vez, configure por ambiente**. A mesma imagem vai para DEV e PRD; mudam só as variáveis de ambiente.

## 2. Conceitos de base

**DevOps** é uma cultura, não uma ferramenta. Antes, o desenvolvimento fazia o código e "jogava por cima do muro" para a infra colocar em produção. DevOps junta os dois e automatiza tudo, do código até a produção, numa **esteira (pipeline) de CI/CD**.

- **CI (Integração Contínua):** cada alteração no código é compilada e testada automaticamente.
- **CD (Entrega/Deploy Contínuo):** o que passou nos testes é publicado automaticamente.

**SRE (Site Reliability Engineering)** é o jeito do Google de fazer operação: tratar operação como problema de engenharia.

| Conceito | O que é | Exemplo |
| --- | --- | --- |
| SLI | A métrica medida | % de requisições com sucesso |
| SLO | A meta para a métrica | 99,9% de sucesso no mês |
| Error budget | Quanto de falha você pode "gastar" | Estourou? Para de lançar novidades e foca em estabilidade |
| Toil | Trabalho manual e repetitivo | Reiniciar serviço na mão toda semana: deve ser automatizado |

**GitOps:** o Git vira a "fonte da verdade" da infraestrutura. Em vez de entrar no vCenter e mudar uma VM na mão, você altera um arquivo no Git, e uma ferramenta (geralmente o **Argo CD**) garante que o ambiente fique igual ao Git. Se alguém mudar algo na mão, a ferramenta desfaz. Pense numa GPO que se reaplica sozinha o tempo todo.

## 3. Linux e terminal

É onde quase tudo roda: comandos, permissões, serviços e logs. Se você vem do Windows, pense no terminal como o PowerShell sem janelas, e no `systemctl` como o "Serviços" do Windows, em texto.

- **Comandos:** `ls`, `cd`, `cat`, `grep`, `find`, `ps`, `top`, `df -h`, `du -sh`. O `man <comando>` é a ajuda embutida.
- **Permissões:** `chmod`, `chown`, `umask`. Arquivo executável precisa de `+x`; segredo nunca vai com permissão aberta.
- **Serviços e logs:** `systemctl status <serviço>`, `journalctl -u <serviço> -f`. Log é a primeira coisa que se lê quando algo quebra.
- **Redirecionamento e pipe:** `>`, `>>`, `|`. Encadear comandos é o começo da automação.

**Exercício:** no terminal do lab, liste os processos do cluster com `ps aux`, ache o processo do k3d e leia os logs dele com `journalctl`. Depois, crie um arquivo, mude as permissões dele e explique o que cada número do `chmod` significa.

## 4. Redes básicas: TCP/IP, DNS, subnets e roteamento

Antes da nuvem, a rede. Quase todo problema de nuvem acaba sendo um problema de rede, então esta seção vem cedo de propósito.

- **TCP/IP:** o modelo em camadas (rede, transporte, aplicação). O IP identifica a máquina; a porta identifica o serviço; o TCP garante a entrega e o UDP não.
- **Subnets e CIDR:** `10.0.0.0/16` é uma rede com 65 mil endereços; `/24` é um pedaço dela com 256. Subnet pública recebe internet; subnet privada, não.
- **Roteamento:** a tabela de rotas diz para onde vai cada pacote. Sem rota, não há conexão, e o erro parece ser de qualquer outra coisa.
- **HTTP/HTTPS:** o protocolo da web e das APIs: método, caminho, cabeçalhos e código de status. O HTTPS é o HTTP com TLS por baixo.

**Exercício:** desenhe a rede do seu laboratório (cluster k3d, Argo CD, aplicação) com IPs, portas e o caminho de uma requisição do navegador até o pod. Depois, use `dig` e `curl -v` para ver o DNS e o HTTP acontecendo.

**DNS (Domain Name System)** é a "lista telefônica" da rede: traduz nomes (`app.empresa.com`) em endereços IP. Você já conhece do AD, onde o DNS é integrado ao domínio. Quando ele falha, nada funciona, mesmo com a rede no ar (foi exatamente o problema do WSL na VPN).

| Registro | Para quê | Exemplo |
| --- | --- | --- |
| A / AAAA | Nome → IPv4 / IPv6 | `app.empresa.com → 10.0.1.20` |
| CNAME | Apelido para outro nome | `www → app.empresa.com` |
| MX | Servidor de e-mail do domínio | `empresa.com → mail.empresa.com` |
| TXT | Texto livre: SPF, DKIM, verificação de domínio | `v=spf1 include:...` |
| NS / SOA | Quem é o "dono" (servidor autoritativo) da zona | `ns-123.awsdns-45.com` |
| PTR | IP → nome (DNS reverso) | `10.0.1.20 → app.empresa.com` |

O **TTL** diz por quantos segundos uma resposta pode ficar em cache: TTL alto = menos consultas, mas mudanças demoram a propagar. Antes de uma migração, baixe o TTL com antecedência. Ferramentas: `dig app.empresa.com`, `nslookup` e `getent hosts` no Linux; `Resolve-DnsName` no PowerShell.

## 5. Git no dia a dia

Todas as ferramentas deste plano (Bitbucket, Azure Repos, Argo CD, Terraform) partem do Git. Não é preciso programar para usá-lo bem.

| Conceito | O que é | Analogia com infra |
| --- | --- | --- |
| Commit | Uma "foto" das alterações, com autor, data e mensagem | Um snapshot de VM com descrição |
| Branch | Uma linha de trabalho paralela, que não mexe na principal (`main`) | Uma cópia da VM para testar antes de mexer na produção |
| Pull request (PR) | Pedido para juntar uma branch na `main`, com revisão e pipeline rodando antes | Uma RDM/mudança que passa pela aprovação do CAB |
| Merge vs rebase | O merge junta as histórias com um commit de junção; o rebase "reaplica" seus commits em cima da `main`, deixando a história linear | Duas formas de consolidar snapshots |
| Conflito | Duas pessoas mudaram a mesma linha; o Git pede que um humano decida | Duas alterações concorrentes na mesma GPO |
| Tag | Um nome fixo para um commit, geralmente a versão (`v1.4.2`) | O rótulo "golden" num template |
| Branch protegida | A `main` só aceita mudanças via PR aprovado e pipeline verde | Ninguém altera produção sem mudança aprovada |

Modelos de trabalho: o **GitFlow** usa branches longas (`develop`, `release/*`, `hotfix/*`) e é comum em times com releases agendadas, típico de bancos; o **trunk-based** usa branches curtas que voltam para a `main` em horas ou dias, e combina com deploy contínuo e GitOps. Versões costumam seguir o **SemVer** (`MAIOR.MENOR.CORREÇÃO`).

Comandos para dominar: `git clone`, `status`, `add`, `commit`, `push`, `pull`, `switch -c`, `log --oneline --graph`, `diff`, `stash`, `revert` (desfaz criando um commit novo, o jeito seguro em branch compartilhada) e o `.gitignore`. Prática: faça todas as alterações do lab por branch e PR no seu GitHub, mesmo trabalhando sozinho.

## 6. Web e APIs

**API** (*Application Programming Interface*) é o contrato pelo qual um sistema conversa com outro. A maioria é **REST sobre HTTP com JSON**: um método (`GET` ler, `POST` criar, `PUT`/`PATCH` alterar, `DELETE` apagar), uma URL (o *endpoint*), cabeçalhos e um corpo, respondidos com um código de status. A autenticação mais comum é o **Bearer token** (`Authorization: Bearer ...`), muitas vezes um JWT emitido por um servidor como o Keycloak, que **expira**. APIs bem feitas publicam um contrato **OpenAPI** (Swagger) com todos os endpoints. Um **API Gateway** (Kong, AWS API Gateway) fica na frente cuidando de autenticação, limite de uso (429) e roteamento. Prática: [módulo F8 do lab](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F8-api.md).

**Payload** (carga útil) é o dado que realmente interessa numa mensagem. Ele vem sem os metadados: sem o cabeçalho de transmissão e sem as outras informações acessórias, que só servem de infraestrutura para levar o conteúdo até o destino. É o **corpo** da informação, a parte útil de tudo o que está sendo transmitido.

```
POST /api/pedidos HTTP/1.1            <- método e endpoint: para onde vai
Host: loja.exemplo.com                <- cabeçalhos: metadados da entrega
Content-Type: application/json           (formato, autenticação, tamanho)
Authorization: Bearer eyJhbGciOi...

{"usuario": "joao", "valor": 100}     <- PAYLOAD: o que a aplicação vai usar
```

Pense numa encomenda: caixa, etiqueta, endereço e código de rastreio são os metadados; o payload é o produto dentro da caixa. A ideia se repete em todas as camadas:

| Onde | Metadados (o "envelope") | Payload (o conteúdo) |
| --- | --- | --- |
| Requisição HTTP / API | método, URL, cabeçalhos | o corpo (JSON, XML, formulário) |
| Pacote de rede | cabeçalhos IP e TCP (origem, destino, portas) | os dados da aplicação |
| Token JWT | cabeçalho (algoritmo) e assinatura | a parte do meio: quem é o usuário, papéis, validade |
| Fila (SQS, Kafka) | atributos, ID, data de envio | o corpo da mensagem |
| Webhook (GitHub, Gitea) | cabeçalhos com o tipo do evento e a assinatura | o JSON com o que aconteceu (push, PR) |

**Por que importa na operação:**

- **Tamanho tem limite:** SQS aceita até 1 MiB; o Nginx recusa corpo acima de `client_max_body_size` com **413**.
- **Erro 400 ou 422** quase sempre é payload errado: campo faltando, tipo trocado, JSON mal formado.
- **Não registre o payload inteiro em log:** ele pode ter senha, CPF ou cartão (LGPD). Registre IDs e o código de status.
- **Payload de JWT não é secreto:** é só base64url e qualquer um lê. A assinatura garante que não foi alterado, não que está escondido.

**Códigos HTTP:** o primeiro dígito já diz de quem é o problema.

| Código | Significado | Onde olhar primeiro |
| --- | --- | --- |
| 200 / 201 | OK / Criado | Nada: deu certo |
| 301 / 302 | Redirecionamento permanente / temporário | Configuração de URL ou proxy |
| 400 | Requisição mal formada | O payload enviado |
| 401 | Não autenticado (falta login ou token) | Keycloak, token expirado |
| 403 | Autenticado, mas sem permissão (ou bloqueado pelo WAF) | Permissões, regras do WAF |
| 404 | Não encontrado | URL, rota, deploy da versão certa |
| 429 | Muitas requisições | Limite de taxa (rate limit) |
| 500 | Erro interno da aplicação | Logs da aplicação |
| 502 | Bad Gateway: o proxy/load balancer não conseguiu falar com a aplicação | App caída, porta errada, security group |
| 503 | Serviço indisponível ou sobrecarregado | Quantidade de réplicas, KEDA, Karpenter |
| 504 | Gateway Timeout: a aplicação demorou demais | Lentidão da app, banco de dados, rede |

Regra rápida: **4xx = erro de quem pediu**, **5xx = erro do servidor**.

## 7. Python para automação de SRE

O Bash resolve comandos encadeados; o Python resolve tudo o que tem lógica, API, JSON e log. Analogia: o Bash é o `.bat` turbinado; o Python é uma linguagem de verdade, com bibliotecas prontas para quase tudo, e é a linguagem que o mercado de SRE mais espera além do shell.

| Tarefa do dia a dia | Como fazer em Python |
| --- | --- |
| Chamar uma API e ler a resposta | `requests.get(url, headers=...)` + `resposta.json()` |
| Ler e filtrar logs | abrir o arquivo, `json.loads` por linha, contar por campo |
| Rodar comandos e checar a saída | `subprocess.run(..., capture_output=True)` |
| Guardar configuração fora do código | variáveis de ambiente (`os.environ`) ou arquivo `.env` |
| Deixar o script repetível | `venv` + `requirements.txt`; nada de instalar pacote no sistema |

O que aprender, nesta ordem: variáveis, listas e dicionários; `if`, laços e funções; ler e escrever arquivos; `json` e `requests`; `logging` no lugar de `print`; `argparse` para parâmetros; e rodar o script por cron ou por um timer do systemd (seção 8).

**Exercício:** um script que consulta a API do Prometheus (ou do GitHub) e imprime um resumo, por exemplo, os 5 endpoints com mais erros 5xx na última hora. Depois, um segundo script que lê um arquivo de log e conta os 5xx por endpoint. Os dois valem como prova de automação: guarde-os num repositório.

## 8. systemd: serviços, timers e logs

**systemd** é o gerenciador de serviços do Linux: ele sobe os serviços na inicialização, reinicia o que morre e guarda os logs. Analogia: o "serviços + agendador de tarefas" do Windows, em texto. Um *unit file* descreve o serviço (o que rodar, como usuário, quando reiniciar); um *timer* substitui o cron com log e dependência. Comandos: `systemctl status`, `systemctl restart`, `journalctl -u <serviço> -f`.

O systemd é a primeira das três peças do Linux que explicam os containers; as outras duas, cgroups e namespaces, estão na seção 10.

**Exercício:** transforme o script Python da seção 7 num service systemd com um timer que roda a cada 15 minutos. Confira o agendamento com `systemctl list-timers` e o resultado com `journalctl -u <serviço>`.

### Checklist da Fase 1

**Conceitos:**

- [ ] Linux e terminal (comandos, permissões, serviços, logs)
- [ ] Linux para SRE: systemd, cgroups e namespaces, a base dos containers (seções 8 e 10)
- [ ] Redes: TCP/IP, DNS, subnets/CIDR, roteamento e HTTP/HTTPS (a rede na nuvem fica na Fase 4)
- [ ] YAML
- [ ] JSON
- [ ] Script Bash
- [ ] Script PowerShell
- [ ] Python para automação de SRE (scripts, APIs, tratamento de logs)
- [ ] Variáveis de ambiente
- [ ] O que é build (em todos os sentidos)
- [ ] API (REST, métodos, tokens, OpenAPI)
- [ ] Payload e códigos HTTP
- [ ] Endpoint: API, health check, métricas, Service/EndpointSlice e VPC Endpoint
- [ ] Git: branch, pull request, merge vs rebase, GitFlow vs trunk-based
- [ ] DevOps, CI/CD, SRE e GitOps

**Prática no laboratório:**

- [ ] **Fundamentos (lab, módulos F1 a F9):** YAML, JSON, script Bash, script PowerShell, variáveis de ambiente, Dockerfile, o que é build, API e endpoint.
- [ ] **Python (seção 7):** o script que consulta a API do Prometheus ou do GitHub e o que conta os 5xx de um log, guardados no seu repositório.
- [ ] **systemd (seção 8):** o script Python rodando por um timer do systemd.
- [ ] **Git (seção 5):** todas as alterações do lab feitas por branch e pull request no seu GitHub.

**Critério de saída:** Avance quando conseguir: criar e versionar arquivos YAML e JSON no Git; escrever um script Bash que resolve um problema real; explicar o que é uma API e ler um código HTTP; escrever um script Python que chama uma API e trata um log; criar um service systemd com timer.

## Fase 2: Containers e Kubernetes (3 semanas, sugestão)

Do container ao cluster: Docker, Kubernetes, bancos de dados e plataformas de gestão.

**Laboratório:** Módulos 1, 6, 7, 8, 11, 15 e 17.

## 9. Docker na prática e registries

O módulo [F6](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F6-dockerfile.md) ensina a **receita** (Dockerfile). Esta seção é a **operação** do container, que é o que você mais vai fazer ao investigar um problema.

| Comando | Para quê |
| --- | --- |
| `docker run -d -p 8080:80 --name web nginx:1.27` | Sobe um container em segundo plano, expondo a porta |
| `docker ps` / `docker ps -a` | Lista containers rodando / todos, inclusive os que morreram |
| `docker logs -f web` | Acompanha o log (o primeiro lugar a olhar) |
| `docker exec -it web sh` | Entra no container que está rodando |
| `docker inspect web` | Mostra tudo em JSON: IP, variáveis, volumes, código de saída |
| `docker images` / `docker image prune` | Lista imagens / limpa as que sobraram |
| `docker build -t app:1.0 .` | Gera uma imagem a partir do Dockerfile |
| `docker compose up -d` | Sobe vários containers descritos num `compose.yaml` (app + banco, por exemplo) |

Conceitos que caem em todo troubleshooting:

- **Volumes:** o disco do container some quando ele é recriado; dados permanentes ficam num volume. Analogia: um disco separado da VM.
- **Redes:** containers na mesma rede do Docker se encontram pelo nome (`db:5432`). `localhost` dentro do container é o próprio container, não a sua máquina.
- **Código de saída:** `Exited (137)` = morto por falta de memória (OOMKilled) ou `kill`; `Exited (1)` = erro da aplicação; leia o `docker logs`.
- **Multi-stage build:** um estágio compila (com Maven ou npm) e o estágio final copia só o artefato para uma imagem pequena. Imagem menor = deploy mais rápido e menos vulnerabilidades.
- **Rodar sem root** (`USER app` no Dockerfile): exigido por OpenShift e por auditorias.

**Tag vs digest:** a tag (`app:1.4.2`, `app:latest`) é um rótulo que pode ser movido para outra imagem; o **digest** (`app@sha256:...`) é a impressão digital imutável. Em produção, nunca use `latest`; em bancos, é comum fixar por digest.

**Registries** são os "repositórios de imagens":

| Registry | Onde | Observação |
| --- | --- | --- |
| Nexus | Self-hosted | Hosted + proxy + group (seção 16); comum em bancos e ambientes sem internet |
| Harbor | Self-hosted, open source (CNCF) | Scan de vulnerabilidades e replicação entre sites embutidos |
| ECR | AWS | Autentica pelo IAM; o EKS puxa sem senha |
| ACR | Azure | Autentica pelo Entra ID; o AKS puxa via managed identity |
| Docker Hub | Internet | Tem limite de downloads para quem não está logado; por isso empresas usam um proxy (Nexus, Harbor) |

Licença: o **Docker Desktop** é pago para empresas com mais de 250 funcionários ou mais de US$ 10 milhões de faturamento ([Docker](https://docs.docker.com/subscription/desktop-license/)), o que inclui a maioria das empresas de TI de grande porte. Confirme se a sua empresa tem licença; se não, use o Docker Engine dentro do WSL (como no lab), o Podman ou o Rancher Desktop.

## 10. cgroups e namespaces: por dentro do container

As outras duas peças do Linux que explicam os containers: cgroups e namespaces.

**cgroups** (grupos de controle) limitam quanto CPU e memória um processo pode usar. É o que está por trás de *requests* e *limits* do Kubernetes: quando você define `limits.memory`, o kubelet escreve esse limite no cgroup do container. Comandos: `systemd-cgtop` e ler `/sys/fs/cgroup/`.

**namespaces** isolam o que um processo vê: processos (PID), rede, sistema de arquivos, nome do host, IPC e usuários. Um container é, no fundo, um processo com namespaces + cgroups. Comandos: `unshare` (criar namespaces novos), `nsenter` (entrar nos namespaces de um processo) e `lsns` (listar).

| Conceito | O que faz | Para ver na prática |
| --- | --- | --- |
| cgroups | Limita CPU e memória por grupo de processos | `systemd-cgtop` |
| namespaces | Isola o que o processo enxerga (PID, rede, disco) | `lsns`, `unshare --pid --fork bash` |

**Exercício:** limite a memória de um processo com cgroups e observe o que acontece quando ele estoura; rode `unshare --pid --fork bash` e veja que o processo não enxerga os outros processos do sistema.

## 11. Kubernetes e escalonamento

**Kubernetes** é como um vCenter com DRS, mas para **containers** em vez de VMs. Um container é um processo isolado com tudo que a aplicação precisa, muito mais leve que uma VM.

- **Freelens:** programa desktop para visualizar e administrar clusters Kubernetes. É a "console do vCenter" do Kubernetes. Fork gratuito do antigo Lens/OpenLens.
- **Karpenter:** escala os **nós** (máquinas EC2) do cluster na AWS. Se faltam recursos, cria a máquina certa em segundos; se sobra, desliga. Parecido com DRS + DPM, mas criando e destruindo servidores.
- **KEDA:** escala os **containers** (pods) com base em eventos: tamanho de uma fila, mensagens no Kafka, horário. Pode até zerar a aplicação quando não há trabalho.

Resumo: o KEDA decide **quantos containers**; o Karpenter decide **quantas máquinas** para rodá-los.

**NKP (Nutanix Kubernetes Platform)** é a plataforma Kubernetes corporativa da Nutanix: ela entrega o Kubernetes "puro" (upstream, certificado pela CNCF) já com o pacote de ferramentas que você teria de montar à mão, como observabilidade, backup, políticas, service mesh e GitOps. O foco declarado é o **Day 2**: atualizar, proteger, monitorar e fazer backup dos clusters depois de criados ([Nutanix](https://www.nutanix.com/library/datasheets/nkp)). Ela nasceu da tecnologia da D2iQ (antigo DKP) e ocupa o lugar do antigo NKE (Karbon) como oferta Kubernetes da Nutanix.

Como funciona: um **cluster de gerenciamento** cria e atualiza os **clusters de trabalho** usando **Cluster API (CAPI)**, um projeto da CNCF em que o próprio cluster é descrito em YAML. A Nutanix afirma que o "NKP usa o Kubernetes Cluster API para toda a automação e o ciclo de vida" ([Nutanix](https://www.nutanix.com/content/nutanix/language-masters/en/products/kubernetes-management-platform)). Na prática, é GitOps aplicado aos próprios clusters.

| Edição | O que inclui |
| --- | --- |
| Starter | Básico no Nutanix AHV: Kubernetes upstream, ciclo de vida dos clusters, ambientes sem internet (air-gapped), driver de storage CSI da Nutanix, RBAC/SSO e ingress. Vem incluída no NCI Pro e Ultimate |
| Pro | Roda também em VMware, bare metal (NKP Metal), AWS, Azure e GCP; stack de observabilidade, backup/restore, DR com NDK, service mesh, GPU NVIDIA |
| Ultimate | Gestão de frota multicloud (inclui gerenciar EKS e AKS), multitenancy, namespace como serviço, GitOps, catálogo de aplicações, custos e anexar qualquer cluster certificado CNCF |

Analogia com infra: o NKP está para o Kubernetes assim como o vCenter + vSphere está para o ESXi isolado. É uma camada de gestão que cria, atualiza e governa muitos clusters de um lugar só. Concorrentes diretos: Red Hat OpenShift, VMware Tanzu e Rancher (SUSE). Faz sentido em clientes que já têm parque Nutanix.

Como estudar no notebook: o NKP precisa de infraestrutura Nutanix, VMware ou nuvem, então não roda no lab de 8 GB. Os conceitos, sim: (1) **Cluster API**, criando um cluster de trabalho a partir de outro com o provider Docker (CAPD) e o `clusterctl`; (2) o "pacote Day 2" que o NKP traz pronto, que você já monta à mão no lab (Argo CD, KEDA, Vault, Traefik); (3) a [documentação e o portal da Nutanix](https://www.nutanix.com/products/kubernetes-management-platform); e pergunte ao time se existe um ambiente NKP de laboratório ou demonstração na empresa ou no cliente.

## 12. Bancos de dados e backup no Kubernetes

Quase toda ferramenta deste plano guarda dados num banco: Backstage, SonarQube, Keycloak e Bitbucket usam **PostgreSQL**; muitos sistemas legados usam **MySQL**; Graylog e apps de catálogo usam **MongoDB**. Você não precisa ser DBA, mas precisa subir, conectar, fazer backup e entender a conexão.

| | PostgreSQL | MySQL | MongoDB |
| --- | --- | --- | --- |
| Modelo | Relacional (tabelas, SQL, `JOIN`) | Relacional | Documentos JSON (NoSQL), esquema flexível |
| Porta | 5432 | 3306 | 27017 |
| Cliente e backup | `psql`, `pg_dump` | `mysql`, `mysqldump` | `mongosh`, `mongodump` |
| Gerenciado na AWS | RDS / Aurora PostgreSQL | RDS / Aurora MySQL | DocumentDB ou MongoDB Atlas |
| Gerenciado na Azure | Azure Database for PostgreSQL | Azure Database for MySQL | Cosmos DB (API MongoDB) |

Pontos que caem no dia a dia:

- **Connection string:** `postgresql://usuario:senha@host:5432/banco`. Dentro do Kubernetes, o host é o nome do Service (`postgres.bancos.svc.cluster.local`), nunca o IP do pod. A senha vem de um Secret ou do cofre.
- **StatefulSet + PVC:** banco no cluster precisa de nome fixo e disco próprio. Em produção, prefira o serviço gerenciado (RDS), com **backup automático**, **Multi-AZ** e **criptografia em repouso com KMS**: é o que auditoria de banco pede.
- **Backup lógico x snapshot:** `pg_dump` exporta os dados em SQL (portável, mais lento); o snapshot do disco/RDS é rápido e completo. Teste a **restauração**, não só o backup.

Analogia: o PostgreSQL é o "SQL Server open source"; o MongoDB, uma pasta de documentos JSON indexados. Prática: [módulo 11](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/11-bancos-de-dados.md), com os três no cluster, backup e restauração. Depois, o [módulo 17](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/17-app-de-teste-sucesso-e-erro.md) sobe uma app de teste que mostra "Parabéns! Aplicação respondendo." quando o banco responde e uma tela de erro genérica, com código de suporte, quando a integração falha. Você quebra o banco, a senha e a rede e acha a causa no log, sem que a tela diga onde está o erro.


### Backup com Velero

Backup e restore de objetos e volumes do Kubernetes para S3 ou Azure Blob; é a resposta para "e se apagarem o namespace?". O NKP Pro já traz backup embutido (seção 11).

## 13. Plataformas de gestão: Rancher, KubeSphere e OpenShift

Criar um cluster é fácil; cuidar de **muitos** é o difícil. As plataformas dão uma console única para vários clusters ou para vários times. Analogia: o **vCenter** para vários ESXi.

| | Rancher (SUSE) | KubeSphere | OpenShift | NKP (seção 11) |
| --- | --- | --- | --- | --- |
| Foco | Gerenciar **qualquer** cluster (EKS, AKS, k3s, RKE2, on-prem) de um lugar | Portal **self-service** dentro do cluster: workspaces por time, pipelines, observabilidade, loja de apps | Distribuição corporativa completa | Frota de clusters Nutanix e nuvens |
| GitOps nativo | Fleet | Extensões de DevOps | OpenShift GitOps (Argo CD) | Sim |
| Licença | Open source (Apache 2.0) | Confira a edição: a distribuição open source mudou em 2025 | Comercial | Comercial |

Pergunta que decide: o cliente precisa **gerenciar muitos clusters** (Rancher, NKP) ou dar um **portal para os times** dentro do cluster (KubeSphere, OpenShift)? O **Freelens** (seção 11) é diferente: um cliente desktop, sem servidor, login nem RBAC central. Prática: [módulo 15](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/15-rancher-e-kubesphere.md), com o Rancher importando o cluster do lab.


### OpenShift

Kubernetes corporativo muito usado em bancos e indústria. Diferenças que mais aparecem: **Routes** em vez de Ingress, **Projects** em vez de namespaces, **SCC**, que bloqueia containers rodando como root (por isso o `USER` no Dockerfile), e o CLI `oc`. O **OpenShift GitOps** é o Argo CD empacotado pela Red Hat. Para praticar de graça: o **Developer Sandbox for Red Hat OpenShift** roda na nuvem da Red Hat (o OpenShift Local precisa de mais memória que o notebook do lab tem).

### Checklist da Fase 2

**Conceitos:**

- [ ] Docker na prática (run, logs, exec, volumes, redes, compose)
- [ ] Dockerfile e multi-stage build
- [ ] Registries de container: Nexus Docker, Harbor, ECR e ACR (tag vs digest)
- [ ] Kubernetes, Freelens, Karpenter e KEDA
- [ ] NKP (Nutanix Kubernetes Platform) e Cluster API
- [ ] OpenShift (Routes, Projects, SCC, `oc`)
- [ ] Rancher e KubeSphere (plataformas de gestão de clusters)
- [ ] Bancos de dados: PostgreSQL, MySQL e MongoDB (StatefulSet, backup, connection string)
- [ ] Backup de Kubernetes com Velero

**Prática no laboratório:**

- [ ] **Docker e Kubernetes (seções 9 e 11):** uma app com Docker Compose; depois o cluster do lab com o Freelens, o KEDA e o troubleshooting de um pod quebrado (módulos 1, 7 e 8).
- [ ] **Bancos de dados (seção 12):** PostgreSQL, MySQL e MongoDB no cluster, backup e restauração (módulo 11).
- [ ] **Plataformas Kubernetes corporativas (seção 13):** **Rancher** importando o cluster do lab (módulo 15), Cluster API e **NKP (Nutanix)**; depois **KubeSphere**, **OpenShift** (Developer Sandbox) e Tanzu.

**Critério de saída:** Avance quando conseguir: subir uma aplicação com Docker Compose; explicar o que fazem o kubelet, o scheduler e o etcd; escalar uma aplicação com o KEDA; achar a causa de um pod em CrashLoopBackOff só com kubectl e logs; subir PostgreSQL e MongoDB no cluster, com backup e restauração.

## Fase 3: GitOps e esteira de CI/CD (4 semanas, sugestão)

O fluxo completo: do commit ao deploy, com GitOps, esteira e portais. Na prática o Argo CD vem antes da esteira completa; siga a ordem do laboratório.

**Laboratório:** Módulos 2, 3, 4, 5, 10 e 14; cicd-lab; pasta backstage/; um workflow de GitHub Actions nos seus repositórios.

## 14. GitOps com Argo CD

**App of Apps vs ApplicationSet:** os dois resolvem o mesmo problema: "tenho 50 aplicações, não quero cadastrar uma por uma no Argo CD".

| | App of Apps | ApplicationSet |
| --- | --- | --- |
| Como funciona | Uma aplicação "mãe" aponta para uma pasta com as aplicações "filhas", escritas à mão | Um gerador: você escreve um modelo e ele cria uma app por cluster, por pasta ou por lista |
| Analogia com infra | Uma OU no AD que contém outras OUs | Um template do VMware fazendo deploy em massa |
| Quando usar | Poucos apps, controle fino de cada um | Muitos clusters, ambientes ou clientes repetidos |

**Helm charts vs Kustomize:** os dois geram os arquivos YAML que descrevem uma aplicação no Kubernetes.

| | Helm | Kustomize |
| --- | --- | --- |
| Como funciona | Pacote (*chart*) com modelos e variáveis no `values.yaml` | Um YAML "base" + "remendos" (*overlays*) por ambiente: dev, hml, prod |
| Analogia com infra | Um instalador MSI ou um `apt install` com parâmetros | Uma configuração padrão com ajustes por site |
| Ponto forte | Instalar software de terceiros pronto (Nginx, Prometheus) | Ajustar o mesmo app por ambiente sem modelos |

Na prática, muitas empresas usam os dois juntos: Helm para software de terceiros, Kustomize para ajustar por ambiente.

**Estratégias de deploy (rolling, blue/green e canary):** o Helm e o Kustomize dizem *o que* vai para o cluster; a estratégia de deploy diz *como* a versão nova substitui a antiga sem derrubar o serviço.

| Estratégia | Como funciona | Vantagem | Custo / risco | Analogia com infra |
| --- | --- | --- | --- | --- |
| Recreate | Desliga tudo da versão antiga e sobe a nova | Simples; nunca há duas versões juntas | Fica fora do ar durante a troca | Janela de manutenção com parada total |
| Rolling update (padrão do Kubernetes) | Troca os pods aos poucos: sobe um novo, derruba um antigo, até acabar | Sem parada e sem máquinas extras | As duas versões atendem juntas por um tempo; voltar atrás é outro rolling | Atualizar os hosts de um cluster VMware um por um, em modo manutenção |
| **Blue/green** | Sobe o ambiente novo inteiro (green) ao lado do atual (blue), testa e vira 100% do tráfego de uma vez; o blue fica pronto para voltar | Rollback instantâneo (só virar a chave de volta); dá para testar a versão nova antes do público | Precisa do dobro de recursos durante a troca; banco de dados compartilhado precisa ser compatível com as duas versões | Ter o site de DR pronto e trocar o DNS ou o VIP do load balancer |
| **Canary** | Manda só uma fatia do tráfego para a versão nova (5% → 25% → 50% → 100%), olhando as métricas a cada passo | Se der erro, só uma pequena parte dos usuários é afetada; a promoção pode ser automática por métricas | Mais complexo: precisa dividir tráfego (Ingress, service mesh ou ALB) e ter boas métricas | O "canário na mina": um grupo piloto de usuários recebe o patch antes de todos |

O nome canary vem dos mineiros que levavam um canário para dentro da mina: se o pássaro passasse mal, havia gás, e todos saíam antes de se machucar. A versão nova é o canário.

Ferramentas: no Kubernetes, o **Argo Rollouts** (do mesmo projeto do Argo CD) troca o Deployment por um recurso *Rollout* com `strategy: blueGreen` ou `strategy: canary`, com passos como `setWeight: 20` e `pause`, e pode consultar o Prometheus para promover ou abortar sozinho. O **Flagger** é a alternativa no ecossistema Flux. Na AWS, o mesmo efeito vem de *target groups* com peso no ALB, de pesos no Route 53 ou do CodeDeploy. Isso se liga ao SRE: o canary é a forma de proteger o **error budget**, porque um erro na versão nova consome só uma fração do orçamento.

## 15. Service mesh: Istio e Linkerd

Um **service mesh** coloca um proxy (um *sidecar*) ao lado de cada pod: toda conversa entre serviços passa por ele. Com isso, o tráfego, a segurança e a observabilidade saem do código da aplicação e vão para a infraestrutura: mTLS automático entre serviços, retries e timeouts, divisão de tráfego para canary e métricas por serviço, sem tocar na aplicação.

Analogia com infra: é uma "portaria" dentro do cluster por onde passa toda conversa entre serviços; como um proxy reverso por pod.

| | Istio | Linkerd |
| --- | --- | --- |
| Proxy | Envoy | Micro-proxy próprio (Rust), bem mais leve |
| Escopo | O mais completo: tráfego, segurança, observabilidade, multi-cluster | Foco no essencial, com simplicidade |
| Curva de aprendizado | Alta | Baixa |
| Quando usar | Ambientes grandes, com muitos times e regras | Quem quer mTLS e métricas por serviço sem operar uma plataforma |

**Quando não usar:** se o cluster é pequeno e o Ingress com boas métricas já resolve, o mesh é complexidade sem retorno. Ele faz sentido quando há muitos serviços conversando entre si e o canary por peso e o mTLS passam a ser exigência.

**Exercício:** instale o Linkerd no cluster do lab (é o mais leve), injete-o num namespace e observe o mTLS entre os serviços e a divisão de tráfego. Depois, repita o canary da seção 14 usando o mesh em vez do Ingress.

## 16. A esteira: código, build, qualidade e artefato

O fluxo típico: o dev faz commit no **Bitbucket**, o **Bamboo** compila com **Maven** ou **Node**, o **SonarQube** analisa, o artefato vai para o **Nexus** e daí para o deploy.

```mermaid
flowchart LR
    C[Commit e push<br/>Bitbucket] --> B[Build e testes<br/>Bamboo + Maven/Node]
    B --> Q{Quality Gate<br/>SonarQube}
    Q -->|aprovado| N[Guardar artefato<br/>Nexus]
    N -->|publica| D[Deploy<br/>Argo CD + Kubernetes]
    Q -->|reprovado| F[Corrigir o código<br/>volta para o dev]
    F -->|novo commit| C
```

Se o SonarQube reprova, nada segue: o código volta para o dev, que corrige e faz um novo commit.

| Ferramenta | O que faz | Analogia com infra |
| --- | --- | --- |
| Bitbucket | Repositório Git da Atlassian (como GitHub/GitLab) | Um file server versionado para código |
| Bamboo | Servidor de CI/CD que executa a pipeline (concorrente do Jenkins) | Um agendador de tarefas que roda scripts a cada commit |
| Jira | Gestão de tarefas ágeis: histórias, bugs, sprints | Um sistema de chamados para o time de desenvolvimento |
| Maven | Build de aplicações **Java**: lê o `pom.xml`, baixa bibliotecas, gera `.jar`/`.war` | O "compilador + instalador de dependências" do Java |
| Node (Node.js) | Roda **JavaScript** fora do navegador; usa o `npm` para baixar bibliotecas | O mesmo papel do Maven, para JavaScript |
| Nexus (Sonatype Nexus Repository) | Repositório de artefatos e proxy/cache de repositórios da internet | Um WSUS para pacotes de software |
| SonarQube | Analisa o código: bugs, vulnerabilidades, duplicação, cobertura de testes | Um scanner de vulnerabilidade, só que no código-fonte |

**Nexus e Sonatype Nexus Repository são a mesma coisa** (Sonatype é a empresa). Em bancos ele é essencial, porque os servidores não acessam a internet direto. O SonarQube tem os **Quality Gates**: se o código não atinge o mínimo, a pipeline é bloqueada.

**Nexus como registry Docker.** Além de `.jar` e pacotes npm, o Nexus guarda **imagens de container**, e é daí que o Kubernetes do cliente puxa as imagens. Ele trabalha com três tipos de repositório, que valem para qualquer formato (Maven, npm, Docker):

| Tipo | O que faz | Exemplo |
| --- | --- | --- |
| hosted | Guarda o que a empresa produz | `docker-hosted` recebe o `docker push` da pipeline |
| proxy | Cache de um repositório da internet | `docker-proxy` espelha o Docker Hub para servidores sem internet |
| group | Junta vários repositórios numa URL só | `docker-group` = hosted + proxy, que é o endereço configurado nos clusters |

No dia a dia: `docker login nexus.empresa.com`, `docker tag app:1.4.2 nexus.empresa.com/time/app:1.4.2` e `docker push`. No Kubernetes, o pod precisa de um `imagePullSecret` com as credenciais do Nexus; sem ele, aparece o erro **ImagePullBackOff**. Outros registries que você vai encontrar: **Harbor** (open source, CNCF), **ECR** (AWS) e **ACR** (Azure). Detalhes na [seção 9](#9-docker-na-prática-e-registries).

**Dá para instalar Jira, Bamboo e Bitbucket localmente?** Sim, na versão **Data Center**, mas ela está sendo descontinuada ([Atlassian](https://www.atlassian.com/licensing/data-center-end-of-life)):

| Data | O que acontece |
| --- | --- |
| 30/03/2026 | Fim da venda de novas licenças Data Center para novos clientes |
| 30/03/2028 | Última data para clientes existentes renovarem |
| 28/03/2029 | Fim de vida: Jira e Bamboo Data Center passam para somente leitura |

O **Bitbucket Data Center é a exceção**: não terá fim de vida, e os clientes existentes ganham uma licença híbrida (Data Center + Cloud). Clientes com Jira e Bamboo locais precisam planejar migração para Cloud ou outra ferramenta.

**Azure DevOps** é a alternativa da Microsoft que junta tudo isso num produto só:

| Serviço | Para quê | Equivalente |
| --- | --- | --- |
| Boards | Backlog, histórias, sprints | Jira |
| Repos | Repositórios Git | Bitbucket, GitHub |
| Pipelines | CI/CD em YAML (`stages` → `jobs` → `steps`) | Bamboo, Jenkins, GitHub Actions |
| Artifacts | Pacotes Maven, npm, NuGet, Python | Nexus |
| Test Plans | Testes manuais | Plugins de teste do Jira |

Existe na nuvem (**Azure DevOps Services**: 5 usuários grátis e 1 job paralelo grátis em agente próprio, com minutos ilimitados) e on-premises (**Azure DevOps Server**, que segue o ciclo de vida moderno da Microsoft). Por isso aparece como opção para clientes que precisam sair do Jira e do Bamboo Data Center. Prática: [módulo 10 do lab](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/10-azure-devops.md).

**Na prática:** o [módulo 14](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/14-esteira-nexus-sonarqube.md) sobe **Nexus** e **SonarQube** no notebook e roda a esteira de uma app **Maven** e de uma app **Node**: testes, cobertura, Quality Gate e publicação do `.jar` e do pacote npm no Nexus. Jira, Bitbucket e Bamboo locais ficam no [cicd-lab](https://github.com/aleknots/kubernetes/blob/main/cicd-lab/README.md).


### Outras ferramentas de CI/CD

- **Jenkins:** o servidor de CI/CD open source mais antigo e ainda muito comum; a pipeline fica num `Jenkinsfile`. Se você entende o Bamboo, entende o Jenkins.
- **GitHub Actions:** CI/CD integrado ao GitHub, com workflows em `.github/workflows/*.yml`. Use nos seus próprios repositórios para praticar.

## 17. GitLab CI

O GitLab CI é o CI/CD embutido no GitLab: a pipeline mora junto com o repositório, no arquivo `.gitlab-ci.yml`. Não precisa de servidor separado de CI, os **runners** (compartilhados ou próprios) executam os trabalhos.

| Conceito | O que é |
| --- | --- |
| `stages` | As fases, em ordem: `lint` → `test` → `build` → `deploy` |
| `job` | Um passo dentro de um stage, com `script` e `image` |
| Runner | O agente que executa o job (compartilhado do GitLab ou instalado por você) |
| `cache` / `artifacts` | O que é reaproveitado entre jobs e o que é guardado ao final |
| `environment` / review apps | Um ambiente por branch ou por merge request, criado e destruído sozinho |

| | GitLab CI | GitHub Actions | Jenkins |
| --- | --- | --- | --- |
| Onde vive a pipeline | `.gitlab-ci.yml`, junto ao código | `.github/workflows/*.yml`, junto ao código | `Jenkinsfile`, junto ao código |
| Quem executa | Runners (compartilhados ou próprios) | Runners (hospedados ou próprios) | Agentes do Jenkins |
| Ponto forte | Tudo num lugar só: repo, CI, registry e ambientes | Ecossistema enorme de actions prontas | O mais antigo e flexível; roda em qualquer lugar |

Analogia com infra: o GitLab CI é o "Azure DevOps do mundo GitLab": repo, pipeline e registry no mesmo produto.

**Exercício:** uma pipeline com stages `lint` → `test` → `build` → `deploy` para uma app de teste, com cache e um ambiente de review por merge request. Depois, compare lado a lado com um workflow de GitHub Actions que faça o mesmo, a comparação ensina mais que cada ferramenta sozinha.

## 18. Portais e automação operacional: Backstage e Rundeck

- **Backstage:** portal do desenvolvedor criado pelo Spotify. Centraliza o catálogo de serviços, a documentação, os donos de cada sistema e "templates" que criam um projeto novo com um clique (repositório + pipeline + deploy prontos). É a base do conceito de **Platform Engineering**.

**Rundeck** é uma ferramenta open source (licença Apache 2.0) de **runbook automation**: transforma procedimentos operacionais (o "passo a passo" que hoje está num documento ou na cabeça de alguém) em **jobs com um botão**, que rodam em vários servidores com controle de acesso, log e histórico ([GitHub](https://github.com/rundeck/rundeck)). Nas palavras do projeto, é um "serviço de runbook automation com console web, ferramentas de linha de comando e uma Web API". Desde 2020 pertence à PagerDuty ([anúncio](https://www.businesswire.com/news/home/20200921005436/en/PagerDuty-to-Acquire-Rundeck-to-Expand-DevOps-Automation-Capabilities-Across-Digital-Operations)): a versão gratuita se chama **Rundeck Community**, e a comercial, **PagerDuty Runbook Automation** (antes "Rundeck Enterprise") ([PagerDuty](https://www.pagerduty.com/support-policy/process-automation/)).

Conceitos principais:

| Conceito | O que é | Exemplo |
| --- | --- | --- |
| Projeto | Agrupa jobs, nós e permissões | "Operação Linux", "Banco de dados" |
| Nós (*nodes*) | Inventário de servidores onde os jobs rodam, por SSH ou WinRM; pode vir de arquivo, AWS, VMware ou CMDB | Todos os servidores com a tag `web` |
| Job | Sequência de passos: comandos, scripts, playbooks Ansible, chamadas de API | "Reiniciar serviço e limpar cache" |
| Opções | Parâmetros que o operador escolhe ao rodar, com lista e validação | Nome do serviço, ambiente |
| ACL | Quem pode ver e rodar cada job | O N1 roda "reiniciar", mas não "apagar" |
| Key Storage | Cofre interno para chaves SSH e senhas (ou integração com Vault) | Chave SSH usada nos nós |
| Agenda e webhooks | Rodar no horário ou disparado por um alerta | Zabbix dispara o job de correção |

Para que serve na prática: **self-service para a operação**. O analista N1 ou o service desk clica em "Reiniciar serviço X" sem precisar de acesso SSH nem de senha de root, e cada execução fica registrada (quem, quando, em quais servidores, com qual saída). Isso reduz o *toil* do SRE e os escalonamentos para o N2/N3. Pode ser integrado à ferramenta de chamados, que chama o job pela API quando um chamado é aprovado.

| | Rundeck | AWX / Ansible Automation Platform | Bamboo / Jenkins / Azure Pipelines |
| --- | --- | --- | --- |
| Foco | Operação do dia a dia (runbooks) | Automação de configuração com Ansible | Build e deploy de software (CI/CD) |
| Quem usa | Operação, NOC, service desk | Times de automação e infra | Desenvolvimento e DevOps |
| Linguagem dos jobs | Qualquer uma: shell, PowerShell, Python, Ansible, API | Playbooks Ansible | YAML de pipeline |
| Analogia com infra | Um "painel de botões" com permissões para tarefas do runbook | Um GPO/SCCM para Linux e rede | A esteira da fábrica de software |

Não são excludentes: é comum o Rundeck ser a "vitrine" para o operador e, por baixo, chamar um playbook Ansible ou um job do AAP.

Como praticar: no Ubuntu, `docker run -d --name rundeck -p 4440:4440 -m 1024m rundeck/rundeck` (confira a tag mais recente no Docker Hub; a versão atual do projeto é a 6.3.0) e acesse http://localhost:4440. Crie um projeto, cadastre o próprio container como nó e faça um job com opção (por exemplo, "verificar URL" chamando o [`verificar-urls.sh`](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/exemplos/verificar-urls.sh) do lab). Depois, dispare esse job pela API com `curl` e um token, ligando com o [módulo F8](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F8-api.md).

### Checklist da Fase 3

**Conceitos:**

- [ ] Service mesh: Istio e Linkerd (conceito, mTLS, divisão de tráfego)
- [ ] Helm vs Kustomize
- [ ] Argo CD (sync, health, self-heal, rollback)
- [ ] App of Apps vs ApplicationSet
- [ ] Estratégias de deploy: rolling update, blue/green e canary
- [ ] Bitbucket, Bamboo e Jira (e o fim do Data Center)
- [ ] Azure DevOps (Boards, Repos, Pipelines, Artifacts)
- [ ] Jenkins, GitHub Actions e GitLab CI
- [ ] Maven, Node, Nexus e SonarQube
- [ ] Backstage (portal do desenvolvedor)
- [ ] Rundeck (runbook automation e self-service para a operação)

**Prática no laboratório:**

- [ ] **GitOps no lab (seção 14):** Argo CD, Helm, Kustomize, App of Apps e ApplicationSet (módulos 2 a 5).
- [ ] **CI/CD na prática:** Bamboo simulado (módulo 9) e **Azure DevOps** com pipeline YAML e aprovação (módulo 10); depois um workflow de **GitHub Actions** nos seus repositórios.
- [ ] **GitLab CI (seção 17):** um pipeline com stages, cache e review apps, comparando com o workflow de GitHub Actions.
- [ ] **A esteira da empresa (seção 16):** Maven e Node publicando no **Nexus** e passando pelo **Quality Gate do SonarQube** (módulo 14); Jira, Bitbucket e Bamboo locais no cicd-lab.
- [ ] **Estratégias de deploy:** rolling update (o lab já usa), depois **blue/green** e **canary** com Argo Rollouts e métricas do Prometheus.
- [ ] **Service mesh (seção 15):** Istio ou Linkerd no cluster do lab, com mTLS entre serviços e divisão de tráfego para canary.
- [ ] **Automação operacional:** **Rundeck** (runbooks com botão e self-service para o N1), comparando com AWX/AAP.

**Critério de saída:** Avance quando conseguir: descrever o fluxo commit, build, teste, Quality Gate, artefato e deploy; subir a esteira com Nexus e SonarQube e publicar um artefato; fazer um deploy blue/green e um canary com Argo Rollouts; explicar a diferença entre Helm e Kustomize e quando usar cada um.

## Fase 4: Nuvem e infraestrutura como código (4 semanas, sugestão)

Infraestrutura como código na AWS e no Azure, com o custo na conta. A trilha própria do infra-lab é seguida aqui (guias 00 a 07 e 09) e na Fase 6 (guias 08 e 10).

**Laboratório:** infra-lab, guias 00 a 07 e 09 (06: problemas comuns; 09: drift e reconciliação); módulo 16 (AWS, rede e segurança, em Terraform).

## 19. Infraestrutura como código: Terraform e Ansible

São as duas ferramentas de automação de infra mais pedidas, e se complementam:

| | Terraform | Ansible |
| --- | --- | --- |
| Pergunta que responde | "Quais recursos devem **existir**?" (VPC, VM, cluster, DNS) | "Como cada servidor deve estar **configurado**?" (pacotes, arquivos, serviços) |
| Estilo | Declarativo: você descreve o estado final | Lista de tarefas idempotentes (rodar duas vezes dá o mesmo resultado) |
| Como acessa | APIs das nuvens e do vSphere, por *providers* | SSH (Linux) e WinRM (Windows), sem agente |
| Analogia com infra | Um vRA/vRealize descrito em arquivo | Um GPO/SCCM para Linux e rede |

**Terraform:** escreva em HCL (`.tf`), rode `terraform init` → `plan` (mostra o que vai mudar, como um "what-if") → `apply`. O **state** registra o que o Terraform criou; em equipe ele fica remoto (S3 ou Azure Storage) com **lock**, e nunca no Git, porque pode conter segredos. **Módulos** são blocos reutilizáveis ("uma VNet padrão da empresa"). Desde 2023 o Terraform tem licença BSL, e a comunidade criou o **OpenTofu** (Linux Foundation), compatível e open source ([HashiCorp](https://www.hashicorp.com/blog/hashicorp-adopts-business-source-license), [OpenTofu](https://opentofu.org)). Existe provider para vSphere e para Nutanix, então você pode começar pelo que já conhece.

**Ansible:** um **inventário** lista os hosts e grupos; um **playbook** em YAML lista as tarefas; **roles** organizam playbooks reutilizáveis. O AWX / Ansible Automation Platform (seção 18) dá a interface web, o agendamento e o RBAC.

Fluxo típico: o Terraform cria a VM ou o cluster → o Ansible configura o sistema → o Argo CD faz o deploy das aplicações no Kubernetes. Tudo isso rodando numa pipeline com PR e aprovação, igual ao código das aplicações.

Como praticar: Terraform com o provider `kubernetes` ou `helm` contra o k3d do lab (sem custo), depois um `plan` contra uma conta AWS ou Azure de teste; Ansible configurando o próprio Ubuntu do WSL ou um container.

**Laboratório completo: [infra-lab](https://github.com/aleknots/infra-lab).** Tudo no notebook, do jeito de empresa:

| Peça | O que faz no lab | Analogia com infra |
| --- | --- | --- |
| **Terraform** com state remoto (PostgreSQL) | cria rede, VMs, Gitea e Atlantis | vRA com banco de configuração |
| **Atlantis** | roda `plan` e `apply` pelo **pull request**: ninguém aplica da própria máquina | uma RFC (mudança) com o "what-if" anexado e aprovação registrada |
| **Infracost** | comenta no PR quanto aquilo custaria na AWS; compara perfil "padrão" x "otimizado" (Graviton, gp3, um NAT, retenção de log) | a planilha de custo da mudança, gerada sozinha |
| **Ansible** | instala tudo dentro das VMs, com inventário lido do state do Terraform | GPO/SCCM para Linux |
| **Stack 1** | Nginx (proxy reverso) + Squid (proxy de saída) → k3s + Argo CD → MongoDB | |
| **Stack 2** | Apache + PHP → MariaDB, com deploy pelo **Jenkins** (JCasC, rollback automático) | |

**Otimização de custos (FinOps) em uma frase por item:** tamanho pela métrica (rightsizing), ARM/Graviton quando a aplicação suporta, gp3 em vez de gp2/io1, Multi-AZ só onde o SLO exige, NAT compartilhado fora de produção, retenção de log com prazo, ciclo de vida no S3, desligar ambiente fora do horário, e **tag de dono em tudo**. **Eficiência operacional:** mudança por PR (auditável e repetível), idempotência (rodar de novo não quebra), versão fixa de tudo, configuração como código (nada clicado), rollback planejado.

### Proxy e proxy reverso

| | Proxy de saída (forward) | Proxy reverso |
| --- | --- | --- |
| Direção | de dentro para fora (servidor → internet) | de fora para dentro (internet → servidor) |
| Quem configura | o **cliente** (`HTTPS_PROXY`, apt, Java) | o **servidor**; o cliente nem sabe que existe |
| Para quê | allowlist de destinos, auditoria, inspeção TLS | roteamento por nome, balanceamento, TLS, rate limit, página de erro |
| Exemplos | proxy corporativo, Squid, Zscaler | Nginx, Apache, HAProxy, ALB, Ingress, Cloudflare |
| Analogia | a portaria que controla quem sai | a recepção que atende quem chega |

Problemas típicos: `NO_PROXY` sem a rede interna, CA da inspeção TLS faltando, programa que ignora a variável (Java, apt, containerd); no reverso, `Host`/`X-Forwarded-For` não repassados, timeout padrão de 60 s, WebSocket sem `Upgrade`. Prática: [infra-lab, guia 07](https://github.com/aleknots/infra-lab/blob/main/docs/07-proxy-e-proxy-reverso.md).


### FinOps: custos e eficiência

Gestão de custos de nuvem. **Tags** obrigatórias (centro de custo, ambiente, dono), **budgets** com alerta, **rightsizing** (VM maior que o necessário), **reservas / savings plans** para carga fixa e **spot** para carga tolerante a interrupção (o Karpenter usa spot). Em outsourcing, o cliente cobra isso do fornecedor.

## 20. Redes e AWS

Esta é a sua maior lacuna e vale priorizar: quase todo problema de nuvem acaba sendo um problema de rede.

- **Transit Gateway:** um "roteador central" na AWS. Sem ele, cada VPC (rede virtual) precisa ser ligada uma a uma com as outras e vira um espaguete. Com ele, todas as VPCs e as conexões com o datacenter se ligam num ponto central (topologia estrela, *hub-and-spoke*).
- **Direct Connect:** um **link físico dedicado** entre o datacenter (do cliente ou do provedor) e a AWS. Diferente da VPN, não passa pela internet: latência estável e mais banda. Comum em montadoras, que têm fábricas e sistemas pesados locais.
- **SD-WAN:** forma moderna de gerenciar a rede entre filiais. Uma console central gerencia todos os roteadores e escolhe automaticamente o melhor caminho (MPLS, internet, 4G) para cada tráfego. Faz sentido para empresas com muitas unidades, como mineradoras (mina, usina, porto).
- **CloudFront:** a **CDN** da AWS. Mantém cópias do conteúdo (imagens, sites) em servidores espalhados pelo mundo, perto do usuário, para carregar mais rápido. Também protege a origem contra ataques e costuma ter o WAF na frente.
- **Bedrock:** serviço da AWS para usar modelos de **IA generativa** (incluindo o Claude, da Anthropic) via API, sem gerenciar servidores com GPU. Os dados ficam na conta AWS do cliente, por isso atrai bancos e indústria.

Como se encaixam: o datacenter chega à AWS pelo **Direct Connect** (ou VPN), entra no **Transit Gateway** e ele distribui o tráfego para as VPCs. As filiais chegam ao datacenter pela **SD-WAN**. Usuários da internet chegam pelo **CloudFront + WAF**. Prática em Terraform (Transit Gateway com duas VPCs, CloudFront + WAF) e com a CLI (Bedrock): [módulo 16](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/16-aws-rede-e-seguranca.md).

**Route 53** é o DNS gerenciado da AWS (o nome vem da porta 53, a do DNS). Além de hospedar zonas públicas (internet) e **privadas** (visíveis só dentro das VPCs), ele tem **políticas de roteamento**: *simple*, *weighted* (pesos, útil para canary e blue/green), *latency* (manda para a região mais rápida), *failover* (com *health checks*: se o site principal cair, responde com o de DR), *geolocation* e outras. O **Route 53 Resolver** com endpoints de entrada e saída resolve o DNS híbrido: a VPC consegue resolver nomes do AD do datacenter e vice-versa, por VPN ou Direct Connect. Analogia: um DNS do Windows com balanceamento e failover embutidos.

**ALB (Application Load Balancer)** é o balanceador de carga da AWS na **camada 7** (HTTP/HTTPS). Ele entende a requisição e decide para onde mandar por **regras**: pelo host (`api.empresa.com` → um grupo; `site.empresa.com` → outro), pelo caminho (`/api/*`), por cabeçalho. Os destinos ficam em **target groups** (instâncias EC2, IPs, pods ou Lambda), com *health check* por grupo e **pesos entre grupos** (canary). Termina o TLS com certificados do ACM e recebe o WAF na frente. No EKS, o *AWS Load Balancer Controller* cria um ALB automaticamente a partir de um Ingress, como o Traefik faz no lab. O **NLB (Network Load Balancer)** é o irmão da **camada 4** (TCP/UDP): não olha o HTTP, só encaminha conexões com latência muito baixa e IP fixo, por isso é usado para protocolos que não são web. Analogia: o F5 (ou o NSX Load Balancer) gerenciado pela AWS; ALB = virtual server HTTP com iRules, NLB = virtual server TCP.

**SQS (Simple Queue Service)** é a **fila de mensagens** gerenciada da AWS. Um sistema (produtor) coloca mensagens na fila e outro (consumidor) as retira no seu ritmo, assim os dois não precisam estar no ar ao mesmo tempo nem ter a mesma velocidade: se chegam 10 mil pedidos de uma vez, eles esperam na fila em vez de derrubar o sistema. Conceitos:

- **Standard x FIFO:** a Standard tem vazão praticamente ilimitada, mas pode entregar fora de ordem e, raramente, em duplicidade; a **FIFO** garante ordem e entrega única, com vazão menor.
- **Visibility timeout:** quando um consumidor pega a mensagem, ela fica "invisível" por um tempo; se ele não apagar a mensagem a tempo (porque travou), ela volta para a fila e outro consumidor tenta.
- **DLQ (dead-letter queue):** mensagens que falharam várias vezes vão para uma fila separada para análise, em vez de travar a fila principal.
- **Tamanho:** até 1 MiB por mensagem desde agosto de 2025 (antes eram 256 KiB) ([AWS](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib)).

Analogia: a fila de senhas de um atendimento; ninguém fica "pendurado" no balcão. Ligação com o que você já estudou: o **KEDA** tem um gatilho `aws-sqs-queue` que escala os pods consumidores pelo tamanho da fila, inclusive até zero quando a fila está vazia.

**EKS (Elastic Kubernetes Service)** é o Kubernetes gerenciado da AWS: a AWS opera o **control plane** (API server, etcd, em várias zonas, com atualizações e backups) e você cuida dos **nós** onde os pods rodam. Custa US$ 0,10 por cluster por hora no suporte padrão; quando a versão do Kubernetes sai do suporte padrão, o cluster entra em suporte estendido por mais 12 meses a US$ 0,60 por hora, o que é um bom motivo para manter os upgrades em dia ([AWS](https://aws.amazon.com/eks/pricing/)). Opções para os nós:

| Opção | Quem gerencia os nós | Quando usar |
| --- | --- | --- |
| Managed node groups | AWS cria e atualiza grupos de EC2; você escolhe tipo e quantidade | Padrão mais comum |
| Karpenter | Cria a EC2 certa sob demanda (seção 11) | Cargas variáveis, otimização de custo |
| **EKS Auto Mode** | A AWS gerencia também os nós, o storage, a rede e o load balancer; cobra uma taxa sobre as EC2 que ela lança | Quem quer o mínimo de operação |
| Fargate | Sem nós visíveis: cada pod roda isolado | Cargas pequenas e esporádicas |
| Hybrid Nodes | Servidores on-premises ou de borda entram como nós do EKS (cobrado por vCPU) | Ambientes híbridos, fábricas |

No EKS aparecem juntas várias peças deste plano: ALB via Ingress, Route 53 para os nomes, Secrets Manager via CSI Driver, Karpenter ou Auto Mode para os nós, KEDA lendo filas do SQS e Argo CD fazendo o deploy. O seu lab no k3d é a versão "de bolso" disso: os manifestos, o Helm e o Argo CD funcionam igual; mudam o Ingress (Traefik → ALB) e o storage. Analogia: o EKS está para o Kubernetes assim como um vCenter gerenciado por terceiros (VMware Cloud on AWS) está para o vCenter que você mesmo instala.

Como praticar sem sustos na fatura: o **EKS Workshop** (eksworkshop.com) tem o roteiro mais completo; em eventos da AWS ele roda em contas temporárias, mas sozinho roda na **sua** conta. Nesse caso, crie antes um **AWS Budget** com alerta e apague tudo no mesmo dia (`eksctl delete cluster`), porque o cluster, o ALB, o NAT Gateway e as EC2 cobram por hora. O **AWS Skill Builder** também tem labs guiados em ambiente da própria AWS (parte deles na assinatura paga).

## 21. Azure (nuvem)

Você já tem uma boa base de AWS; a maior parte dos conceitos é igual, só mudam os nomes. Vários clientes de indústria são muito Microsoft (AD, Office 365, SAP no Azure), por isso esta lacuna pesa.

**Hierarquia:** **tenant** (o diretório Entra ID da empresa) → **management groups** → **subscriptions** (a unidade de cobrança e de limite, como uma conta AWS) → **resource groups** (pastas de recursos que nascem e morrem juntos) → recursos. O **Azure Policy**, aplicado num management group, impõe regras em tudo abaixo (ex.: "só a região Brazil South", "disco sempre criptografado"). Analogia: florestas, OUs e GPOs do AD.

| Necessidade | AWS (você já estudou) | Azure |
| --- | --- | --- |
| Identidade e SSO | IAM Identity Center | **Entra ID** (o antigo Azure AD, renomeado em 2023) |
| Permissões | IAM policies e roles | **Azure RBAC** (roles atribuídas num escopo: management group, subscription, RG, recurso) |
| Identidade de sistema | IAM Role para EC2 / Pod Identity | **Managed identity** / **Workload Identity** no AKS |
| Teto da organização | SCP (Organizations) | Azure Policy em management groups |
| Rede virtual | VPC + subnets + security groups | **VNet** + subnets + **NSG** |
| Hub central de redes | Transit Gateway | VNet **hub-and-spoke** com peering ou **Virtual WAN** |
| Link dedicado | Direct Connect | **ExpressRoute** |
| Acesso privado a serviços PaaS | VPC Endpoint / PrivateLink | **Private Endpoint** |
| DNS | Route 53 | **Azure DNS** e **Private DNS zones** |
| Balanceador L7 | ALB | **Application Gateway** (com WAF) |
| Balanceador L4 | NLB | **Azure Load Balancer** |
| CDN global + WAF | CloudFront + WAF | **Front Door** |
| VMs | EC2 | **Virtual Machines** e VM Scale Sets |
| Kubernetes gerenciado | EKS | **AKS** |
| Registry | ECR | **ACR** |
| Segredos e chaves | Secrets Manager e KMS | **Key Vault** |
| Fila de mensagens | SQS | **Service Bus** (e Storage Queues) |
| Monitoramento | CloudWatch | **Azure Monitor**, **Log Analytics** (consultas em KQL) e **Application Insights** |
| IA generativa | Bedrock | **Azure AI Foundry** / Azure OpenAI |
| Custos | Cost Explorer e Budgets | **Cost Management** e Budgets |

**AKS** na prática: a Microsoft opera o control plane; os nós ficam em **node pools** (VM Scale Sets). O AKS puxa imagens do ACR com a managed identity do cluster (`az aks update --attach-acr`), e os pods acessam o Key Vault com **Workload Identity** + **CSI Driver do Key Vault**, o mesmo padrão do Vault CSI que você fez no [módulo 9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/09-ambiente-corporativo.md). O Argo CD, o Helm e o KEDA funcionam igual ao lab.

Ferramentas: a CLI `az` (roda no PowerShell e no Linux), o **Cloud Shell** no portal (já autenticado, nada para instalar) e o **Bicep** ou o Terraform para criar recursos por código.

Como praticar: a [conta gratuita do Azure](https://azure.microsoft.com/free/) dá crédito para os primeiros 30 dias e serviços gratuitos por 12 meses; o **Microsoft Learn** tem trilhas e sandboxes grátis para AZ-900 e AZ-104. Como na AWS, crie um **Budget** com alerta antes e apague o resource group inteiro ao terminar (`az group delete -n meu-rg`). Pergunte também se a empresa tem subscriptions de laboratório ou créditos de parceiro (MPN/Visual Studio).

### Checklist da Fase 4

**Conceitos:**

- [ ] Terraform (state, plan/apply, módulos) e OpenTofu
- [ ] Atlantis (plan/apply pelo pull request, locks) e Infracost (custo no PR)
- [ ] FinOps: rightsizing, Graviton, gp3, NAT, retenção de logs, tags de custo
- [ ] Ansible (inventário, playbooks, idempotência)
- [ ] Apache e Nginx (virtual host, proxy reverso, rate limit)
- [ ] Proxy de saída (Squid, `HTTPS_PROXY`/`NO_PROXY`, CA de inspeção TLS)
- [ ] Transit Gateway, Direct Connect e SD-WAN
- [ ] CloudFront e Bedrock
- [ ] DNS e Route 53
- [ ] ALB (e NLB)
- [ ] SQS (filas de mensagens)
- [ ] EKS (Kubernetes gerenciado da AWS)
- [ ] Hierarquia: tenant, management groups, subscriptions, resource groups, Azure Policy
- [ ] Entra ID, RBAC do Azure e managed identities
- [ ] Redes: VNet, NSG, peering, hub-and-spoke, ExpressRoute, Private Endpoint
- [ ] Application Gateway, Front Door e Azure Load Balancer
- [ ] AKS, ACR e Workload Identity
- [ ] Azure Monitor, Log Analytics e Application Insights

**Prática no laboratório:**

- [ ] **Terraform e Ansible (seção 19):** o próximo passo natural para quem vem de VMware.
- [ ] **infra-lab:** Terraform + **Atlantis** (infra por PR) + **Infracost** (custo no PR), **Ansible** nas VMs; stack Nginx/MongoDB/Argo CD e stack Apache/MariaDB/**Jenkins**; proxy de saída (Squid) e proxy reverso (Nginx). Siga a [trilha DevOps/SRE](https://github.com/aleknots/infra-lab/blob/main/docs/trilha-devops-sre.md).
- [ ] **AWS em código (seções 20 e 25):** EC2 criptografada com KMS, CloudFront + WAF, Transit Gateway, Direct Connect/SD-WAN e Bedrock (módulo 16).
- [ ] **AWS na prática:** DNS e Route 53, ALB/NLB, SQS (com KEDA) e **EKS** (EKS Workshop), ligando com o que o lab já faz no k3d.
- [ ] **Azure (seção 21):** certificação **AZ-900** e depois **AZ-104**; na prática, VNet + AKS + ACR + Key Vault, repetindo o lab no AKS.

**Critério de saída:** Avance quando conseguir: criar uma VPC com Terraform e aplicar por pull request com Atlantis; explicar o que o state guarda e por que ele não vai para o Git; estimar o custo de uma mudança com Infracost; comparar AWS e Azure para a mesma arquitetura (rede, identidade e Kubernetes gerenciado).

## Fase 5: Observabilidade e SRE (3 semanas, sugestão)

Ver o sistema, medir o que importa e reagir a incidentes.

**Laboratório:** kube-prometheus-stack; módulo 8 revisitado, agora com métricas; módulo 17 (incidentes simulados e postmortem); exercícios de chaos no cluster.

## 22. Observabilidade e SRE na prática

Sem medir, não existe SLO nem error budget: é aqui que o SRE da seção 2 sai do papel.

**Os três sinais:**

| Sinal | O que é | Ferramentas comuns |
| --- | --- | --- |
| Métricas | Números ao longo do tempo (CPU, requisições/s, % de erro) | Prometheus, CloudWatch, Azure Monitor, Zabbix |
| Logs | Eventos em texto, linha a linha | Loki, Elastic (ELK), Log Analytics, Splunk |
| Traces | O caminho de uma requisição passando por vários serviços, com o tempo de cada etapa | Jaeger, Tempo, Application Insights, X-Ray |

O **OpenTelemetry** é o padrão aberto para coletar os três; **Grafana** é a tela que junta tudo; o **Alertmanager** envia os alertas. Plataformas comerciais (Dynatrace, New Relic) fazem tudo isso num produto só e são comuns em grandes clientes: descubra qual cada cliente usa.

**O que medir:** os **4 golden signals** do Google: **latência**, **tráfego**, **erros** e **saturação**. Exemplo de SLI de disponibilidade em PromQL:

```promql
sum(rate(http_requests_total{status!~"5.."}[30d])) / sum(rate(http_requests_total[30d]))
```

Boa prática de SRE: alertar pelo **consumo do error budget** (*burn rate*), e não por "CPU acima de 80%". Alerta que não exige ação vira ruído e é ignorado.

**Incidentes e postmortem:**

- Defina **severidade** (SEV1 = cliente parado; SEV3 = degradação sem impacto) e quem é o **incident commander**, que coordena e não "mete a mão".
- Primeiro **restaure o serviço** (rollback, failover), depois investigue a causa.
- **Postmortem sem culpados** (*blameless*): linha do tempo, impacto, causa raiz, o que funcionou e **ações com dono e prazo**. A pergunta é "por que o sistema permitiu?", não "quem errou?".
- **Runbooks** para os alertas mais comuns, idealmente automatizados no Rundeck (seção 18).

**ITIL:** **incidente** = restaurar o serviço o mais rápido possível; **problema** = encontrar e eliminar a causa raiz de incidentes repetidos; **mudança** = alteração controlada (*standard*, pré-aprovada; *normal*, passa pelo CAB; *emergencial*). Em GitOps, o pull request aprovado pode ser a evidência da mudança. Métricas que gestores pedem: **MTTR** (tempo médio para restaurar) e **MTBF** (tempo médio entre falhas).

Como praticar: instale o chart `kube-prometheus-stack` (Prometheus + Grafana + Alertmanager) no k3d do lab, crie um painel com os golden signals da aplicação e um alerta; depois escreva um postmortem de um incidente simulado (derrube um pod do Vault, por exemplo). O stack consome bastante memória: pare outras cargas do lab antes.

## 23. Chaos engineering

**Chaos engineering** é testar a resiliência com experimentos controlados: em vez de esperar a falha acontecer de madrugada, você provoca a falha num horário combinado, com o raio de impacto limitado, e prova que o sistema aguenta, ou descobre onde ele quebra.

| Experimento | O que ele prova |
| --- | --- |
| Apagar um pod | Réplicas, readiness e o tempo de recuperação |
| Cortar a rede de um serviço | Timeouts, retries e o fallback |
| Drenar um nó | PodDisruptionBudget e o agendamento em outro nó |
| Matar o banco por 1 minuto | Reconnect, pool de conexões e a tela de erro genérica |
| Latência artificial | Se o timeout e o circuit breaker funcionam |

Regras: **hipótese antes** ("o serviço volta em menos de 30 s sem erro visível"); **raio limitado** (um namespace, um serviço, fora do horário de pico); **plano de rollback**; **medir o SLO** durante o experimento; e nunca em produção sem aprovação, o lugar de treinar é o lab. Um dia combinado de experimentos com o time se chama **game day**.

**Exercício:** no cluster do lab, apague um pod da app de teste (módulo 17), aplique uma NetworkPolicy que corta a rede de um serviço e drene um nó, medindo em cada caso o tempo de recuperação e o impacto no SLO. Anote o resultado: o experimento que não ensina nada foi mal desenhado.

## 24. On-call e gestão de incidentes

O **on-call** (plantão) é quem responde quando o alerta dispara fora do horário. A ferramenta de on-call recebe o alerta do Prometheus/Alertmanager e decide quem avisar, por qual canal e quando escalar.

| Conceito | O que é |
| --- | --- |
| Escala de plantão | Quem está de plantão em cada período, com revezamento |
| Política de escalonamento | Se quem está de plantão não responde em X minutos, avisa o próximo |
| Acknowledge / resolve | "Vi o alerta e estou cuidando" / "resolvido" |
| Fadiga de alerta | Alerta demais, sem ação, faz o time ignorar até o alerta importante |
| Incident commander | Quem coordena o incidente e não "mete a mão" (seção 22) |

| Ferramenta | Para quê | Atenção |
| --- | --- | --- |
| PagerDuty | Plataforma de resposta a incidentes: escalas, escalonamento, automação e runbooks | Referência de mercado |
| Opsgenie | Alertas e on-call da Atlassian | A Atlassian anunciou a transição das capacidades do Opsgenie para o Jira Service Management: fim de vendas em 04/06/2025 e fim de suporte em 05/04/2027 ([Atlassian](https://www.atlassian.com/blog/company-news/evolution-of-it-operations)). Para adotar algo novo, prefira o PagerDuty ou o Jira Service Management |

O fluxo completo: o Prometheus detecta → o Alertmanager envia → a ferramenta de on-call acorda quem está de plantão → a pessoa confirma (acknowledge) → se não responder, escala → resolve → **postmortem** (seção 22). Alerta que não exige ação vira ruído: ajuste o alerta, não o plantonista.

**Exercício:** desenhe a escala de plantão do seu time (ou de um time fictício) com o fluxo de escalonamento, e simule um incidente do módulo 17 do lab seguindo o fluxo até o postmortem.

### Checklist da Fase 5

**Conceitos:**

- [ ] Observabilidade: métricas, logs e traces (Prometheus, Grafana, Loki, OpenTelemetry)
- [ ] SLO na prática: golden signals, alertas por error budget
- [ ] Incidentes, postmortem e on-call
- [ ] Ferramentas de on-call: PagerDuty e Opsgenie (escalonamento, plantão)
- [ ] Chaos engineering (experimentos controlados, game days)

**Prática no laboratório:**

- [ ] **Observabilidade (seção 22):** kube-prometheus-stack no lab, golden signals, um SLO e um alerta por error budget.
- [ ] **Chaos engineering (seção 23):** um experimento controlado no lab: derrubar um pod ou cortar a rede de um serviço e medir o impacto no SLO.
- [ ] **Incidentes, on-call e ITIL v4 (seções 22, 24 e 28):** escrever um postmortem de um incidente simulado no lab; montar uma escala de plantão com escalonamento; mapear o incidente às práticas do ITIL v4. (a parte de ITIL continua na Fase 7)

**Critério de saída:** Avance quando conseguir: montar um painel com os 4 golden signals e um alerta por error budget; escrever um postmortem sem culpados de um incidente simulado; rodar um experimento de chaos com hipótese, raio limitado e medição do SLO; desenhar uma escala de plantão com escalonamento.

## Fase 6: Segurança e DevSecOps (3 semanas, sugestão)

Identidade, segredos e segurança dentro da esteira.

**Laboratório:** Módulo 9 revisitado (ambiente corporativo: cofre de segredos com CSI Driver e rotação de senhas); módulos 12 (Secrets e TLS) e 13 (Keycloak e SSO); infra-lab, guias 08 (segredos e cofre) e 10 (vulnerabilidades); exercícios de Trivy, Kyverno e cert-manager.

## 25. Segurança e identidade

| Termo | O que é | Analogia com infra |
| --- | --- | --- |
| Keycloak | Servidor de identidade open source (SSO) com OAuth2, OpenID Connect e SAML; costuma se conectar ao AD via LDAP | Um ADFS / Azure AD |
| Rotação de senhas | Trocar senhas e chaves automaticamente (ex.: a cada 30 dias); a aplicação busca a senha num cofre como AWS Secrets Manager, HashiCorp Vault ou CyberArk | Uma política de expiração de senha do AD, só que para contas de serviço e sem ninguém digitar |
| EC2 criptografada | VM da AWS com discos (EBS) criptografados por chaves do KMS | VM Encryption no vSphere ou BitLocker |
| WAF | Firewall que entende HTTP e bloqueia ataques como SQL Injection, XSS e bots | Firewall de rede olha IP e porta; o WAF olha o conteúdo da requisição |
| CORS | Regra do navegador: o site `a.com` só chama a API de `b.com` se `b.com` liberar | Uma ACL que o servidor da API publica para o navegador respeitar |
| CSP | Cabeçalho que diz ao navegador de quais origens ele pode carregar scripts, imagens e estilos | Uma lista de aplicações permitidas (AppLocker) para a página |

Dicas práticas:

- Rotação de senhas é cobrada em auditorias de bancos.
- Na AWS dá para ativar "criptografia EBS por padrão": todo disco novo já nasce criptografado.
- O erro *"blocked by CORS policy"* aparece no console do navegador e se corrige no **servidor da API**, não no navegador.
- Prática: Keycloak com realm, usuários, grupos e tokens OIDC no [módulo 13](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/13-keycloak-sso.md); EC2 criptografada com KMS e WAF na frente do CloudFront, em Terraform, no [módulo 16](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/16-aws-rede-e-seguranca.md).

**Infisical** é uma plataforma de gestão de segredos **open source** (o núcleo tem licença MIT; só os recursos enterprise da pasta `ee/` têm licença comercial), que pode rodar na nuvem deles (Infisical Cloud) ou **self-hosted** na sua infraestrutura ([Infisical](https://infisical.com), [GitHub](https://github.com/Infisical/infisical)). Ela concorre com o HashiCorp Vault, mas com foco em ser simples para times de desenvolvimento: uma interface web organizada por projeto e ambiente (dev, staging, prod), em vez de caminhos e políticas escritas à mão.

O que ela faz:

- **Segredos:** guarda variáveis por projeto e ambiente, com RBAC, histórico de versões, auditoria, fluxo de aprovação e **rotação** e **segredos dinâmicos** (credenciais de curta duração criadas sob demanda).
- **Sincronização:** empurra segredos para GitHub, GitLab, AWS e outros, e se integra com Terraform, Ansible, Docker e Jenkins.
- **Kubernetes:** um *operator* com o recurso `InfisicalStaticSecret` copia os segredos para um Secret do Kubernetes e pode **reiniciar o Deployment sozinho** quando um segredo muda ([documentação](https://infisical.com/docs/integrations/platforms/kubernetes/overview)). Também funciona via External Secrets Operator.
- **Varredura de segredos:** o CLI procura senhas esquecidas no código e no histórico do Git, e o `infisical scan install --pre-commit-hook` bloqueia um commit que contenha segredo. Útil para repositórios públicos como os seus.
- **Além de segredos:** certificados (PKI e CA privada), acesso privilegiado com gravação de sessão e KMS.

| | HashiCorp Vault | AWS Secrets Manager | Infisical |
| --- | --- | --- | --- |
| Onde roda | Self-hosted ou HCP (nuvem) | Só AWS | Self-hosted ou nuvem |
| Licença | BSL (não é mais open source clássico) | Serviço pago por segredo | MIT no núcleo |
| Curva de aprendizado | Alta (políticas, auth methods, unseal) | Baixa, se você já está na AWS | Baixa: interface por projeto e ambiente |
| Kubernetes | CSI provider, agent injector | CSI provider (ASCP) | Operator + External Secrets |
| Ponto forte | Padrão de mercado em grandes empresas e bancos | Integração nativa com IAM e RDS | Experiência do desenvolvedor e scanning |

Como praticar: crie uma conta gratuita no Infisical Cloud ou suba localmente com `docker compose` (o repositório oficial traz o `docker-compose.prod.yml`); depois instale o operator no k3d do lab e repita o exercício de rotação do [módulo 9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/09-ambiente-corporativo.md) trocando o Vault pelo Infisical. Pare o cluster antes de subir o Infisical local, por causa da memória.

**Identidade e acesso: roles, RBAC e companhia.** Toda ferramenta deste plano responde a duas perguntas, nesta ordem: **quem é você?** (autenticação, *AuthN*: senha, SSO, token, certificado) e **o que você pode fazer?** (autorização, *AuthZ*). Você já faz isso no AD; só mudam os nomes.

| Conceito | O que é | No AD |
| --- | --- | --- |
| Identidade | Quem pede acesso: pessoa ou sistema | Conta de usuário |
| Conta de serviço | Identidade de um programa, não de uma pessoa | Conta de serviço / gMSA |
| Grupo | Conjunto de identidades que recebem o mesmo acesso | Grupo de segurança |
| **Role (papel)** | Um conjunto nomeado de permissões ("leitor", "operador", "admin") | Uma delegação pronta (ex.: "reset de senha na OU X") |
| Permissão / política | A regra em si: ação + recurso ("ler pods", "escrever no bucket") | ACL / permissão NTFS |
| Binding / atribuição | Liga a role a uma identidade ou grupo, num escopo | Aplicar a delegação a um grupo numa OU |
| **RBAC** | *Role-Based Access Control*: acesso dado por papéis, não pessoa a pessoa | Dar acesso ao grupo, nunca ao usuário direto |
| ABAC | Acesso por atributos/tags ("só recursos com tag `ambiente=dev`") | Filtros por atributo do usuário |
| Menor privilégio | Cada um recebe só o mínimo necessário | Ninguém no Domain Admins "por precaução" |

A mesma ideia em cada ferramenta:

| | Kubernetes | AWS IAM | Argo CD |
| --- | --- | --- | --- |
| Identidade de pessoa | Usuário ou grupo vindo do SSO/OIDC (o Kubernetes não guarda usuários) | Usuário do IAM Identity Center (SSO) | Usuário local ou do SSO (Keycloak, Entra ID) |
| Identidade de sistema | **ServiceAccount** | **IAM Role** assumida pelo serviço | Token de projeto |
| Onde ficam as permissões | **Role** (num namespace) ou **ClusterRole** (no cluster todo) | **Policy** em JSON (Allow/Deny, Action, Resource) | `policy.csv` (`p, role:leitor, applications, get, */*, allow`) |
| Como liga | **RoleBinding** / **ClusterRoleBinding** | Policy anexada à role; *trust policy* diz quem pode assumi-la | Linha `g, grupo, role:leitor` |
| Papéis prontos | `view`, `edit`, `admin`, `cluster-admin` | Políticas gerenciadas pela AWS (ReadOnlyAccess etc.) | `role:readonly`, `role:admin` |

**Kubernetes RBAC** só tem regras de **permissão** (não existe "negar"): tudo o que não foi liberado está proibido. Repare que o papel pronto `view` lê quase tudo num namespace, **menos Secrets**. Você já usou RBAC no lab sem perceber: a ServiceAccount `recall-web` do [módulo 9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/09-ambiente-corporativo.md) é a identidade que o Vault confere antes de entregar a senha. Exercício no cluster do lab:

```bash
kubectl -n web-helm-dev create serviceaccount leitor
kubectl -n web-helm-dev create rolebinding leitor-view --clusterrole=view --serviceaccount=web-helm-dev:leitor
kubectl auth can-i list pods    -n web-helm-dev --as=system:serviceaccount:web-helm-dev:leitor   # yes
kubectl auth can-i delete pods  -n web-helm-dev --as=system:serviceaccount:web-helm-dev:leitor   # no
kubectl auth can-i get secrets  -n web-helm-dev --as=system:serviceaccount:web-helm-dev:leitor   # no
kubectl auth can-i list pods    -n web-helm-prd --as=system:serviceaccount:web-helm-dev:leitor   # no (outro namespace)
```

**AWS IAM** tem três peças que aparecem em toda arquitetura: (1) **policies** em JSON, onde um `Deny` explícito sempre vence um `Allow`; (2) **roles**, identidades sem senha fixa que alguém ou algo "assume" por um tempo (**AssumeRole**) e recebe credenciais temporárias, conforme a **trust policy**; (3) para acesso entre contas de empresas diferentes, o **ExternalId** evita que um terceiro use a sua role por engano (o problema do *confused deputy*). Por isso arquiteturas de automação escrevem "AssumeRole + ExternalId" para acessar as contas-alvo. Acima de tudo isso, as **SCPs** do AWS Organizations definem o teto do que qualquer conta pode fazer.

**Kubernetes + AWS (EKS):** para **pessoas** entrarem no cluster, a AWS recomenda as **access entries** no lugar do antigo ConfigMap `aws-auth`, e o EKS Auto Mode exige access entries ([AWS](https://docs.aws.amazon.com/eks/latest/userguide/grant-k8s-access.html)). Para **pods** acessarem serviços da AWS (ler um SQS, um S3), a ServiceAccount do pod é ligada a uma IAM Role com **EKS Pod Identity** (mais novo e simples) ou **IRSA**. Assim nenhuma chave de acesso fica gravada no container.

Boas práticas que valem para todos: dê acesso a **grupos**, nunca a pessoas; uma ServiceAccount ou role **por aplicação**; credenciais **temporárias** em vez de chaves fixas; `cluster-admin` e `AdministratorAccess` só para quebra-vidro, com auditoria; e **revise acessos periodicamente**, que é exatamente o que auditorias de bancos pedem.

## 26. Secrets, base64, TLS e endpoint

**Opaque e base64.** Um Secret do Kubernetes do tipo `Opaque` (o padrão) guarda os valores em **base64**, que é só **codificação**: `echo 'TGFiLVNlbmhhLTEyMw==' | base64 -d` mostra a senha. **Não é criptografia.** O que protege um Secret é o **RBAC** (quem pode ler), a **criptografia do etcd** (KMS no EKS/AKS) e **não guardá-lo no Git** (use Vault, Secrets Manager, Infisical, Sealed Secrets ou SOPS).

| Conceito | Volta ao original? | Exemplo |
| --- | --- | --- |
| Codificação | Sim, sem chave | base64, URL encoding |
| Hash | Não (só compara) | SHA-256, bcrypt |
| Criptografia | Só com a chave | AES com KMS, RSA, TLS |

Tipos de Secret que você vai encontrar: `Opaque` (genérico), `kubernetes.io/tls` (`tls.crt` + `tls.key`), `kubernetes.io/dockerconfigjson` (login de registry para `imagePullSecrets`), `kubernetes.io/basic-auth` e `kubernetes.io/ssh-auth`. Com `stringData:` você escreve em texto e o Kubernetes converte para base64; com `data:` você já entrega em base64.

**SSL/TLS.** O TLS (o "SSL" de hoje) criptografa o tráfego e prova a identidade do servidor com um **certificado**: nome (SAN), validade, chave pública e a assinatura da **CA**. O cliente confia se montar a cadeia até uma raiz conhecida. Erros típicos: certificado **expirado**, `unknown authority` (CA interna não instalada), **nome** que não bate com o SAN. **mTLS** é quando os dois lados apresentam certificado. A seção 27 traz o `openssl s_client` e o cert-manager.

**Endpoint.** "O ponto que atende uma chamada", e o sentido muda com o contexto:

| Contexto | Endpoint é | Exemplo |
| --- | --- | --- |
| API | URL + método de uma operação | `GET /v1/pedidos/42` |
| Saúde e métricas | Rotas que o Kubernetes, o load balancer e o Prometheus chamam | `/healthz`, `/readyz`, `/metrics` |
| Kubernetes | Os IP:porta dos pods **prontos** atrás de um Service | `EndpointSlice` |
| Nuvem | Endereço da API do serviço, ou acesso **privado** a ele sem internet | **VPC Endpoint** (AWS), **Private Endpoint** (Azure) |
| Segurança | O computador do usuário | "EDR de endpoint" |

Em SRE, o endpoint é **onde se mede**: o SLI de disponibilidade costuma ser "% de respostas 2xx do endpoint". Prática: [F9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F9-endpoint.md) (endpoints) e [módulo 12](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/12-secrets-e-tls.md) (Secrets e HTTPS com uma CA interna).

## 27. DevSecOps e certificados

Segurança dentro da esteira, e não só no fim. Cada etapa do pipeline da seção 16 ganha uma verificação:

| Etapa | Verificação | Ferramentas |
| --- | --- | --- |
| Commit | Segredo esquecido no código | Infisical scan, gitleaks |
| Build | **SAST**: falhas no código-fonte | SonarQube |
| Build | **SCA**: bibliotecas com vulnerabilidades conhecidas (CVE) e licenças | Sonatype Lifecycle (Nexus IQ), OWASP Dependency-Check, Dependabot |
| Imagem | Scan da imagem do container | **Trivy**, scan do Harbor, Defender for Containers, ECR scan |
| Imagem | Assinatura da imagem (prova de origem) | Cosign (Sigstore) |
| Deploy | Políticas no cluster: proibir root, `latest`, imagem de registry não autorizado | **Kyverno**, OPA Gatekeeper |
| Produção | **DAST**: ataque simulado à aplicação no ar | OWASP ZAP |

Comece pelo Trivy, que é um único comando: `trivy image nginx:1.27`.

### Vulnerabilidades: CVE, CVSS e onde consultar

Uma **vulnerabilidade** é uma falha num software que deixa alguém fazer o que não devia: ler dados, executar comandos, derrubar o serviço. Quando ela se torna pública, ganha um **CVE** (*Common Vulnerabilities and Exposures*), um código único que todo mundo usa para falar da mesma falha: o scanner, o fornecedor, o time de segurança, a notícia.

- **Formato:** `CVE-ANO-NÚMERO`, como `CVE-2021-44228`. O ano é o de registro, não necessariamente o da descoberta; o número tem 4 dígitos ou mais.
- **Quem cria:** o programa CVE é mantido pela MITRE com financiamento da CISA (agência de cibersegurança dos EUA). Quem dá o número são as **CNAs**, organizações autorizadas: fabricantes como Microsoft, Red Hat e Google, o GitHub, projetos de código aberto e CERTs nacionais.
- **Nem toda falha tem CVE:** algumas aparecem só com código do ecossistema (`GHSA-xxxx-xxxx-xxxx` no GitHub, `PYSEC-...` no Python) ou do fabricante. Os scanners juntam tudo.

**Os termos que aparecem num relatório de vulnerabilidade**

| Termo | O que é |
| --- | --- |
| **CWE** | O **tipo** de erro por trás da falha: CWE-79 (XSS), CWE-89 (SQL injection), CWE-787 (escrita fora da memória). O CVE é *a* falha; o CWE é *a categoria*. |
| **CVSS** | Nota de **gravidade** de 0 a 10, calculada pelo vetor de ataque (rede ou local), complexidade, privilégio exigido e impacto. Faixas: **baixa** 0,1–3,9 · **média** 4,0–6,9 · **alta** 7,0–8,9 · **crítica** 9,0–10. Versões 3.1 e 4.0 convivem. |
| **EPSS** | **Probabilidade** (0 a 100%) de a falha ser explorada nos próximos 30 dias, calculada pelo FIRST a partir do que se vê na internet. Responde "isso vai ser atacado?", não "isso é grave?". |
| **KEV** | *Known Exploited Vulnerabilities*: lista da CISA com falhas **que já estão sendo exploradas**. Está no KEV, é urgente, seja qual for a nota. |
| **Exploit** / **PoC** | Código que aproveita a falha. Com exploit público, o risco sobe muito. |
| **Zero-day** | Falha explorada antes de existir correção. |
| **Fixed version** | A versão do pacote que já corrige. Sem ela, só resta mitigar (desligar o recurso, bloquear na rede, WAF) ou aceitar o risco. |
| **Backport** | A distribuição (Ubuntu, Debian, Red Hat) corrige a falha **sem** mudar o número principal da versão: o `openssl 3.0.13` do Ubuntu pode estar corrigido e o de outro lugar não. Por isso o scanner precisa ler os avisos da distribuição, não só comparar números. |
| **Dependência transitiva** | A biblioteca que veio junto com outra, sem você pedir. É onde mora boa parte dos CVEs (o Log4Shell foi assim). |
| **SBOM** | *Software Bill of Materials*: a lista de tudo o que está dentro de um software ou imagem, com versões (formatos CycloneDX e SPDX). Sem inventário, não há como saber se um CVE novo te afeta. |
| **VEX** | Declaração do fornecedor: "este CVE está no pacote, mas não afeta o produto" (ou afeta, e como). Corta o ruído do scanner. |

**Onde ver as vulnerabilidades**

| Onde | Para quê |
| --- | --- |
| [nvd.nist.gov](https://nvd.nist.gov) | Banco do governo dos EUA (NIST): cada CVE com CVSS, CWE e os produtos afetados. A referência mais citada. |
| [cve.org](https://www.cve.org) | O registro oficial dos CVEs (o texto original, quem registrou). |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | O que já está sendo explorado. Primeira lista a olhar ao priorizar. |
| [FIRST EPSS](https://www.first.org/epss) | A probabilidade de exploração de cada CVE. |
| [GitHub Advisory Database](https://github.com/advisories) | Bibliotecas de npm, PyPI, Maven, Go, NuGet, RubyGems. É o que o Dependabot usa. |
| [osv.dev](https://osv.dev) | Banco aberto do Google que junta vários ecossistemas e distribuições, com API. |
| [ubuntu.com/security](https://ubuntu.com/security/cves) · [Debian Security Tracker](https://security-tracker.debian.org/tracker/) · [Red Hat CVE Database](https://access.redhat.com/security/security-updates/cve) | Se o pacote **da distribuição** já foi corrigido (avisos USN, DSA, RHSA). Responde a dúvida do backport. |
| [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide) | Windows, Office, Azure, Exchange. Atualizações na *Patch Tuesday*, a segunda terça de cada mês. |
| [EUVD](https://euvd.enisa.europa.eu) | Banco europeu (ENISA), alternativa ao NVD. |
| [CERT.br](https://www.cert.br) | Centro de resposta a incidentes do Brasil: alertas e boas práticas em português. |
| Avisos do fabricante | Cisco, Fortinet, VMware, Palo Alto, Citrix, Oracle (*Critical Patch Update*): equipamentos e produtos fechados só aparecem bem descritos ali. |

**Como priorizar** (não dá para corrigir tudo, e nem precisa):

1. **Está no KEV?** Corrige já.
2. **EPSS alto?** Vai ser atacado logo.
3. **CVSS alto ou crítico, com correção disponível.**
4. **Exposição e alcance:** está num serviço aberto para a internet ou numa ferramenta que nem roda? O código chama a parte vulnerável?

Um CVSS 9.8 numa biblioteca que nunca é chamada pesa menos que um 7.5 num servidor web exposto que está no KEV.

**Como funciona numa empresa:** inventário (SBOM de cada imagem e servidor) → **varredura contínua** (Trivy ou Grype no CI e no registry; Qualys, Tenable ou Rapid7 nos servidores; Wiz, Prisma Cloud ou Defender for Cloud na nuvem) → priorização → correção **por PR**, com **SLA por gravidade** (comum: crítica em 7 a 15 dias, alta em 30, média em 90) → ou **exceção de risco** aprovada, com motivo e prazo → o scan seguinte confirma. Renovate e Dependabot abrem sozinhos os PRs de atualização; DefectDojo junta o resultado de todas as ferramentas, com dono e prazo.

**Casos para conhecer**

| CVE | Apelido | Lição |
| --- | --- | --- |
| CVE-2014-0160 | Heartbleed (OpenSSL) | Uma biblioteca no meio de tudo, e meia internet vulnerável ao mesmo tempo. |
| CVE-2021-44228 | Log4Shell (Log4j) | Nota 10, dependência transitiva: as empresas não sabiam que tinham. Nasceu ali a pressão por SBOM. |
| CVE-2024-3094 | Backdoor do xz | Ataque à **cadeia de suprimentos**: um mantenedor de confiança colocou a porta dos fundos. Achado por acaso, por causa de 500 ms a mais no SSH. |
| CVE-2024-6387 | regreSSHion (OpenSSH) | Uma falha corrigida em 2006 voltou numa mudança de 2020. Teste de regressão também é segurança. |

Prática: [infra-lab, guia 10](https://github.com/aleknots/infra-lab/blob/main/docs/10-vulnerabilidades.md), com a varredura real das imagens do lab, o gate no CI e o risco aceito com prazo.

**Certificados e TLS:** boa parte dos incidentes "misteriosos" é certificado expirado. Entenda a **cadeia** (certificado do site → intermediária → raiz), a diferença entre CA pública e **CA interna** (comum em bancos e fábricas, e que precisa ser instalada nos containers que chamam serviços internos) e como inspecionar:

```bash
openssl s_client -connect app.empresa.com:443 -servername app.empresa.com </dev/null | openssl x509 -noout -subject -issuer -dates
```

No Kubernetes, o **cert-manager** emite e renova certificados sozinho (Let's Encrypt ou a CA interna). Na nuvem, o ACM (AWS) e o Key Vault (Azure) fazem o mesmo papel.

### Checklist da Fase 6

**Conceitos:**

- [ ] DevSecOps: SAST, SCA, scan de imagem (Trivy) e policies (Kyverno)
- [ ] Vulnerabilidades: CVE, CVSS, EPSS, KEV e onde consultar (NVD, GitHub Advisories, avisos da distribuição)
- [ ] Keycloak e rotação de senhas
- [ ] Secrets do Kubernetes: Opaque, base64 x criptografia, tipos de Secret
- [ ] SSL/TLS: certificado, cadeia, CA interna, mTLS e os erros mais comuns
- [ ] Gestão de segredos: Vault, AWS Secrets Manager, Azure Key Vault e Infisical
- [ ] Identidade e acesso: RBAC, roles, AWS IAM, Entra ID e contas de serviço
- [ ] EC2 criptografada, WAF, CORS e CSP

**Prática no laboratório:**

- [ ] **Secrets e TLS (seção 26):** Opaque x base64, tipos de Secret e HTTPS com CA interna pelo cert-manager (módulo 12).
- [ ] **Gestão de segredos:** Vault com CSI Driver (módulo 9), depois **Infisical** (operator no Kubernetes e varredura de segredos no Git).
- [ ] **DevSecOps (seção 27):** Trivy nas imagens do lab, uma política Kyverno e cert-manager.
- [ ] **Vulnerabilidades (seção 27):** varra as imagens do infra-lab (guia 10), escolha um CVE e ache no NVD a nota, no FIRST o EPSS e no KEV se já é explorado; corrija a app-status por PR.
- [ ] **SSO com Keycloak (seção 25):** realm, client, tokens OIDC e o claim `groups` virando permissão (módulo 13).
- [ ] **Identidade e acesso:** RBAC no Kubernetes (exercício com `kubectl auth can-i` no lab), RBAC do Argo CD, AWS IAM (policies, roles, AssumeRole, access entries e Pod Identity no EKS) e Azure RBAC com managed identities.

**Critério de saída:** Avance quando conseguir: explicar por que base64 não é criptografia e onde guardar um segredo; configurar RBAC no Kubernetes e no Argo CD e testar com `kubectl auth can-i`; varrer uma imagem com Trivy e priorizar um CVE com KEV, EPSS e CVSS; emitir um certificado com cert-manager.

## Fase 7: Gestão de serviços, ITIL 4 e o dia a dia do SRE (2 semanas, sugestão)

A operação organizada: ITIL 4, a rotina do SRE e o contexto dos clientes.

**Laboratório:** Nenhum módulo novo. Reutilizar: módulo 17 (incidente simulado mapeado às práticas do ITIL 4); Rundeck; Backstage.

## 28. ITIL v4 na prática

**ITSM (IT Service Management)**, ou **Gerenciamento de Serviços de TI**, é o conjunto de processos, práticas e ferramentas para planejar, entregar, operar e melhorar os serviços de TI de uma organização, do pedido do usuário ao incidente em produção. O **ITIL v4** é o framework mais usado no mundo para fazer ITSM: ele não diz *qual ferramenta* usar; diz *como organizar o trabalho*.

### Os principais conceitos

| Conceito | O que é | Exemplo | Objetivo |
| --- | --- | --- | --- |
| **Incident (Incidente)** | Uma interrupção não planejada ou redução da qualidade de um serviço | Aplicação AWS fora do ar, API retornando HTTP 500 ou cluster Kubernetes indisponível | Restaurar o serviço |
| **Problem (Problema)** | Causa real ou potencial de um ou mais incidentes | Descobrir por que a aplicação cai repetidamente por falta de memória | Identificar e eliminar a causa |
| **Change (Mudança)** | Alteração planejada ou controlada em um serviço ou componente de TI | Atualizar a versão do Kubernetes, alterar regras de Security Group ou modificar uma configuração de produção | Controlar riscos da mudança |
| **Service Request (Solicitação de serviço)** | Pedido padronizado de um usuário ou equipe | Solicitar acesso ao AWS Console, criação de usuário ou provisionamento de uma VM | Atender uma solicitação |

**Sistema de valor do serviço (SVS):** tudo gira em torno de gerar valor. Os componentes: os 7 princípios orientadores, a governança, a cadeia de valor do serviço, as práticas e a melhoria contínua.

**As 4 dimensões** (olhe para as quatro, não só para a tecnologia): organizações e pessoas; informação e tecnologia; parceiros e fornecedores; fluxos de valor e processos.

**Os 7 princípios orientadores:** focar no valor; começar de onde você está; progredir iterativamente com feedback; colaborar e promover visibilidade; pensar e trabalhar de forma holística; manter simples e prático; otimizar e automatizar.

| Prática | Objetivo | No dia a dia do SRE/DevOps |
| --- | --- | --- |
| Gestão de incidentes | Restaurar o serviço o mais rápido possível | Alerta → plantão → rollback/failover → postmortem |
| Gestão de problemas | Eliminar a causa raiz de incidentes repetidos | O postmortem vira ação com dono e prazo |
| Habilitação de mudança | Controlar mudanças com risco avaliado | PR aprovado como evidência de mudança; CAB quando o risco pede |
| Gestão de requisições | Atender pedidos padrão com fluxo definido | Self-service no Rundeck ou no Backstage |
| Central de serviços | Um ponto único de contato | O canal onde o incidente chega e é acompanhado |
| Monitoramento e gestão de eventos | Detectar e tratar eventos antes de virarem incidentes | Alertas por error budget, não por CPU |
| Gestão de nível de serviço | Acordar e medir o nível esperado | O SLO é o acordo, medido todo dia (seção 22) |

**As 34 práticas do ITIL 4**, em três grupos:

- **Gestão geral (14):** gestão da arquitetura, melhoria contínua, gestão da segurança da informação, gestão do conhecimento, medição e relatórios, gestão de mudança organizacional, gestão de portfólio, gestão de projetos, gestão de relacionamentos, gestão de riscos, gestão financeira de serviços, gestão da estratégia, gestão de fornecedores, gestão de pessoas e talentos.
- **Gestão de serviços (17):** gestão da disponibilidade, análise de negócio, gestão da capacidade e do desempenho, habilitação de mudança, gestão de incidentes, gestão de ativos de TI, monitoramento e gestão de eventos, gestão de problemas, gestão de releases, gestão do catálogo de serviços, gestão da configuração de serviços, gestão da continuidade de serviços, design de serviços, central de serviços, gestão de nível de serviço, gestão de requisições de serviço, validação e testes de serviços.
- **Gestão técnica (3):** gestão de implantação, gestão de infraestrutura e plataforma, desenvolvimento e gestão de software.

No dia a dia, as que mais aparecem para o SRE são as da tabela acima: incidente, problema, mudança, requisição, central de serviços, monitoramento e nível de serviço.

Analogia com infra: o ITIL é o "manual de operação" que o runbook executa, o SRE vive dentro dele, com o GitOps como evidência da mudança.

**Exercício:** pegue um incidente simulado do lab (módulo 17) e mapeie cada passo às práticas acima; depois, escreva o registro de mudança de um deploy como se fosse passar por um CAB.

## 29. O dia a dia do SRE/DevOps

A rotina que une tudo neste guia. Não é um cargo de apagar incêndio: é um ciclo de medir, melhorar e automatizar.

- **Checar os dashboards:** golden signals (latência, tráfego, erros, saturação) e o error budget, o dia começa pelos números, não pelos e-mails.
- **Revisar os alertas da noite:** o que disparou, o que foi ruído, o que vira ação (seção 22).
- **Passagem de plantão:** o que aconteceu, o que ficou pendente, quem está de plantão (seção 24).
- **Triar alertas:** todo alerta precisa de uma ação; alerta sem ação é ajustado ou removido.
- **Trabalho planejado:** deploys e mudanças por PR, com rollback pensado antes de começar.
- **Automatizar um toil:** o trabalho manual e repetitivo da semana vira script, job ou runbook (seções 18, 7).
- **Revisar o error budget da semana:** se está acabando, frear lançamentos e focar em estabilidade (seção 22).
- **Postmortem:** após cada incidente, sem culpados, com linha do tempo, causa raiz e ações com dono e prazo.
- **Revisar acessos e certificados:** certificado perto de expirar, acesso que não faz mais sentido (seções 25, 27).
- **Registrar o dia:** pendências, decisões e o que aprendeu, o registro vira o próximo postmortem e a próxima automação.

## 30. Contexto dos clientes

O que costuma pesar em cada setor. **É o perfil típico, não a stack confirmada:** valide com o time quais ferramentas cada cliente usa de fato e anote aqui.

| Setor (clientes) | O que costuma importar | Onde estudar neste plano |
| --- | --- | --- |
| Banco | Regulação do Banco Central: a **Resolução CMN 4.893/2021** exige política de segurança cibernética e regras para contratar processamento e nuvem; **LGPD**; ambientes sem internet; rotação de segredos; trilha de auditoria; gestão de mudanças rígida (CAB, janelas) | Seções 16 (Nexus proxy), 25, 27 e 28 (ITIL) |
| Montadora | Ambiente híbrido fábrica + nuvem, links dedicados, Kubernetes corporativo (OpenShift, AKS ou EKS), integração com SAP, padrões globais definidos pela matriz | Seções 11, 13 (OpenShift), 20 e 21 |
| Indústria, mineração e distribuição | Muitas unidades (mina, fábrica, filiais) ligadas por SD-WAN, forte presença Microsoft e SAP, sistemas de automação industrial (OT) separados da rede corporativa, foco em custo | Seções 19 (Terraform e FinOps), 20 e 21 |

**SAP do ponto de vista de infra:** você não precisa ser consultor SAP, mas vai encontrar SAP em quase todos esses clientes. Saiba o básico: o banco **SAP HANA** roda em memória e exige VMs certificadas (grandes); os ambientes seguem a paisagem **DEV → QAS → PRD**; quem administra o SAP é o time **Basis**, e a infra cuida de VM, storage, rede, backup e DR; e a migração para nuvem costuma vir no pacote **RISE with SAP**, em Azure, AWS ou GCP.

**Exercício:** monte com o time uma tabela "cliente × ferramentas" (repositório, CI/CD, registry, Kubernetes, nuvem, monitoramento, ITSM).

### Checklist da Fase 7

**Conceitos:**

- [ ] ITIL v4: sistema de valor do serviço, 4 dimensões, práticas de incidente, problema, mudança e requisição
- [ ] Compliance bancário: Resolução CMN 4.893, LGPD, trilha de auditoria
- [ ] SAP do ponto de vista de infra (SAP em Azure/AWS, janelas, backup)

**Prática no laboratório:**

- [ ] **O dia a dia do SRE/DevOps (seção 29):** seguir o checklist da rotina por uma semana: dashboards, alertas, error budget e postmortem.
- [ ] **Contexto dos clientes (seção 30):** tabela cliente × ferramentas preenchida com o time.

**Critério de saída:** Avance quando conseguir: mapear um incidente às práticas do ITIL 4 (incidente, problema, mudança e requisição); seguir o checklist da rotina por uma semana; montar a tabela cliente por ferramentas com o time.

## Fase 8: Projeto final: o lab AWS (3 semanas, sugestão)

O mesmo fluxo do gitops-lab, agora na nuvem de verdade, juntando tudo.

**Laboratório:** Lab AWS completo (DevOps-SRE).

## 31. Projeto final: o lab AWS

O curso termina com o mesmo fluxo do gitops-lab, agora na nuvem de verdade. Sem teoria nova: é a hora de juntar Kubernetes, GitOps, infraestrutura como código, observabilidade e segurança num só projeto.

**O que construir:** o lab AWS completo (repositório DevOps-SRE): Terraform em 3 stacks (backend S3 do state, rede e VPC, EC2 com ALB, CloudWatch e Lambda scheduler), Ansible instalando Docker e um cluster K3s com Prometheus e Grafana, e as duas aplicações publicadas (o formulário com Nginx, FastAPI e PostgreSQL; o Graylog com MongoDB e OpenSearch). O roteiro completo está no [README do lab AWS](https://github.com/aleknots/DevOps-SRE).

**Atenção:** o lab está validado e aguardando a primeira execução. Se você for a primeira pessoa a rodar, registre o resultado e, se algo quebrar, abra uma issue ou um PR (ver Como contribuir, no fechamento).

**O curso termina quando:** o lab estiver no ar com as duas aplicações publicadas e os dashboards no Grafana, o destroy executado sem sobrar recurso, e você conseguir explicar a arquitetura inteira (rede, IAM, Kubernetes, GitOps e observabilidade) com as próprias palavras.

### Checklist da Fase 8

**Prática no laboratório:**

- [ ] **Terraform:** as 3 stacks no ar (backend S3, rede e VPC, EC2 com ALB, CloudWatch e Lambda scheduler) com `./lab.sh deploy dev`.
- [ ] **Ansible:** Docker e o cluster K3s configurados com `ansible-playbook site.yml`.
- [ ] **Aplicações:** o formulário (Nginx, FastAPI e PostgreSQL) e o Graylog (MongoDB e OpenSearch) publicados no cluster.
- [ ] **Observabilidade:** dashboards no Grafana e um alerta funcionando.
- [ ] **Custo:** `./lab.sh destroy dev` executado e nenhum recurso sobrando na conta.
- [ ] **Explicação:** a arquitetura inteira (rede, IAM, Kubernetes, GitOps e observabilidade) explicada com as próprias palavras, num desenho ou num README.

**Critério de saída:** O curso termina quando o lab estiver no ar com as duas aplicações publicadas e os dashboards no Grafana, o destroy executado sem sobrar recurso, e você conseguir explicar a arquitetura inteira com as próprias palavras.

## Depois do curso: certificações

Não é uma fase, e sim o próximo passo, no ritmo de cada pessoa. AWS Cloud Practitioner e depois Solutions Architect Associate (após a Fase 4); AZ-900 e depois AZ-104 (após a Fase 4); CKA (após as Fases 2 e 3, com o lab dominado).

- [ ] **AWS:** certificação *Cloud Practitioner* e depois *Solutions Architect Associate* (cobrem VPC, EC2, KMS, Transit Gateway, Direct Connect, CloudFront).
- [ ] **Certificação Kubernetes:** **CKA** (Certified Kubernetes Administrator), quando o lab estiver dominado.

## Apêndice: Mapa teoria e prática

Cada tema anotado tem a teoria neste plano e a prática num módulo do [laboratório](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/README.md#roteiro-de-estudo). Os módulos estão em `kubernetes/gitops-lab/modulos/`. A tabela segue a ordem de estudo: fundamentos (F1 a F9), módulos 1 a 17, depois o Backstage e o infra-lab (guias 01 a 07). Os temas das últimas linhas da tabela (Python, GitLab CI, service mesh, chaos, on-call, systemd e ITIL) não têm módulo dedicado: a prática está descrita na própria seção.

| Anotação | Teoria (seção) | Prática no lab |
| --- | --- | --- |
| YAML | 1 | [F1](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F1-yaml.md) |
| JSON | 1 e 6 | [F2](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F2-json.md) |
| Payload | 6 | [F2](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F2-json.md) e [Módulo 6](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/06-http-cors-csp.md) |
| Script Bash | 1 | [F3](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F3-bash.md) |
| Script PowerShell | 1 | [F4](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F4-powershell.md) |
| Variáveis de ambiente | 1 | [F5](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F5-variaveis-de-ambiente.md) |
| Dockerfile | 1 e 9 | [F6](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F6-dockerfile.md) |
| O que é build em todos os sentidos | 1 | [F7](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F7-build.md) |
| API | 1 e 6 | [F8](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F8-api.md) |
| Entender endpoint em DevOps e SRE | 26 | [F9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/fundamentos/F9-endpoint.md) |
| Freelens | 11 | [Módulo 1](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/01-primeiros-passos.md) |
| DevOps, GitOps | 2 | [Módulo 2](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/02-gitops-argocd.md) |
| Helm charts vs Kustomize | 14 | [Módulos 3](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/03-helm.md) e [4](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/04-kustomize.md) |
| App of Apps vs ApplicationSet | 14 | [Módulo 5](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/05-app-of-apps-vs-applicationset.md) |
| CORS, CSP, erros HTTP | 6 e 25 | [Módulo 6](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/06-http-cors-csp.md) |
| Karpenter, KEDA | 11 | [Módulo 7](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/07-keda-e-karpenter.md) |
| Troubleshooting no Kubernetes | 11 e 22 | [Módulo 8](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/08-troubleshooting.md) |
| Rotação de senhas | 25 | [Módulo 9](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/09-ambiente-corporativo.md) (Vault) |
| Azure DevOps | 16 | [Módulo 10](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/10-azure-devops.md) |
| PostgreSQL, MongoDB, MySQL | 12 | [Módulo 11](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/11-bancos-de-dados.md) |
| Diferenças Opaque/base64 e etc. | 26 | [Módulo 12](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/12-secrets-e-tls.md) |
| SSL/TLS | 27 e 26 | [Módulo 12](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/12-secrets-e-tls.md) |
| Keycloak | 25 | [Módulo 13](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/13-keycloak-sso.md) |
| SonarQube, Sonatype Nexus Repository, Nexus, Maven, Node | 16 | [Módulo 14](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/14-esteira-nexus-sonarqube.md) |
| Jira, Bamboo, Bitbucket instalados localmente (instância) | 16 | [Módulo 14](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/14-esteira-nexus-sonarqube.md#jira-bitbucket-e-bamboo-locais-instância-própria) e [cicd-lab](https://github.com/aleknots/kubernetes/blob/main/cicd-lab/README.md) |
| KubeSphere, Rancher | 13 | [Módulo 15](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/15-rancher-e-kubesphere.md) |
| EC2 criptografada | 25 e 20 | [Módulo 16](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/16-aws-rede-e-seguranca.md) |
| Transit Gateway, Direct Connect, SD-WAN | 20 | [Módulo 16](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/16-aws-rede-e-seguranca.md) |
| WAF, CloudFront | 25 e 20 | [Módulo 16](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/16-aws-rede-e-seguranca.md) |
| Bedrock | 20 | [Módulo 16](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/16-aws-rede-e-seguranca.md) |
| App de teste: tela de sucesso e de erro | 12 | [Módulo 17](https://github.com/aleknots/kubernetes/blob/main/gitops-lab/modulos/17-app-de-teste-sucesso-e-erro.md) |
| Backstage | 18 | [kubernetes/backstage](https://github.com/aleknots/kubernetes/blob/main/backstage/README.md) |
| Terraform e Atlantis, otimização de custos e eficiência operacional | 19 | [infra-lab](https://github.com/aleknots/infra-lab/blob/main/README.md): [01](https://github.com/aleknots/infra-lab/blob/main/docs/01-subir-o-laboratorio.md), [04](https://github.com/aleknots/infra-lab/blob/main/docs/04-dia-a-dia.md), [05 custos](https://github.com/aleknots/infra-lab/blob/main/docs/05-custos-finops.md) |
| Nginx, MongoDB e Argo CD em VMs | 19 | [infra-lab, guia 02](https://github.com/aleknots/infra-lab/blob/main/docs/02-stack1.md) |
| Ansible, Apache e Jenkins | 19 e 16 | [infra-lab, guia 03](https://github.com/aleknots/infra-lab/blob/main/docs/03-stack2.md) (Apache + MariaDB + Jenkins) |
| Infracost | 19 | [infra-lab, guia 05](https://github.com/aleknots/infra-lab/blob/main/docs/05-custos-finops.md) |
| Proxy e proxy reverso | 19 | [infra-lab, guia 07](https://github.com/aleknots/infra-lab/blob/main/docs/07-proxy-e-proxy-reverso.md) (Squid e Nginx) |
| Segredos fora do Git: cofre (OpenBao/Vault) | 25 | [infra-lab, guia 08](https://github.com/aleknots/infra-lab/blob/main/docs/08-segredos-e-cofre.md) |
| Trilha completa, do terminal à infraestrutura por pull request | - | [Trilha DevOps/SRE](https://github.com/aleknots/infra-lab/blob/main/docs/trilha-devops-sre.md) |
| Python para automação | 7 | Exercício na seção 7 (sem módulo no lab) |
| GitLab CI | 17 | Exercício na seção 17 (compare com um workflow de GitHub Actions) |
| Service mesh: Istio e Linkerd | 15 | Exercício na seção 15 (no cluster do lab) |
| Chaos engineering | 23 | Exercício na seção 23 (no cluster do lab) |
| PagerDuty e Opsgenie | 24 | Exercício na seção 24 (com alertas do lab) |
| systemd, cgroups e namespaces | 8 e 10 | Exercício nas seções 8 e 10 (no lab, com `systemctl`, `systemd-cgtop` e `unshare`) |
| ITIL v4 | 28 | Exercício na seção 28 (com um incidente simulado no lab) |

## Como contribuir

Este guia é público e aberto. Para sugerir um tema, corrigir algo ou melhorar um exemplo:

1. Abra uma **issue** descrevendo a sugestão ou o erro, com a fonte oficial quando houver.
2. Para contribuir com texto, faça um **fork**, crie uma branch com o nome do tema e abra um **pull request** com a descrição do que mudou e por quê.
3. Mantenha o estilo do guia: pt-BR, analogia com o mundo de infra quando fizer sentido, links para fontes oficiais e exemplos sem segredos, senhas ou dados reais.
4. Não invente preços, datas ou fatos: se algo não puder ser confirmado numa fonte oficial, escreva de forma genérica ou deixe de fora.

Toda contribuição passa por revisão antes de entrar. O guia é distribuído sob a licença MIT (ver `LICENSE`).

## Fontes

- [Atlassian – Data Center end of life](https://www.atlassian.com/licensing/data-center-end-of-life)
- [Atlassian – Migração e licença híbrida do Bitbucket](https://www.atlassian.com/migration)
- [Seibert Group – End of life Atlassian Data Center](https://us.seibert.group/blog/end-of-life-atlassian-data-center)
- [Microsoft – Preços do Azure DevOps Services](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/)
- [Visual Studio Magazine – Azure DevOps Server on-premises chega à versão GA](https://visualstudiomagazine.com/Articles/2025/12/09/On-Premises-Azure-DevOps-Server-Reaches-GA.aspx)
- [Nutanix – Datasheet do NKP (edições)](https://www.nutanix.com/library/datasheets/nkp)
- [Nutanix – Página do Nutanix Kubernetes Platform](https://www.nutanix.com/content/nutanix/language-masters/en/products/kubernetes-management-platform)
- [Infisical – site oficial](https://infisical.com)
- [Infisical – repositório e licença no GitHub](https://github.com/Infisical/infisical)
- [Infisical – Kubernetes Operator](https://infisical.com/docs/integrations/platforms/kubernetes/overview)
- [Rundeck – repositório e licença no GitHub](https://github.com/rundeck/rundeck)
- [Business Wire – PagerDuty adquire o Rundeck (2020)](https://www.businesswire.com/news/home/20200921005436/en/PagerDuty-to-Acquire-Rundeck-to-Expand-DevOps-Automation-Capabilities-Across-Digital-Operations)
- [PagerDuty – política de suporte do Process Automation / Runbook Automation](https://www.pagerduty.com/support-policy/process-automation/)
- [AWS – SQS aumenta o tamanho máximo da mensagem para 1 MiB (ago/2025)](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib)
- [AWS – Preços do Amazon EKS](https://aws.amazon.com/eks/pricing/)
- [AWS – Acesso de pessoas ao EKS: access entries e ConfigMap aws-auth](https://docs.aws.amazon.com/eks/latest/userguide/grant-k8s-access.html)
- [Kubernetes – Usando a autorização RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Docker – Licença do Docker Desktop](https://docs.docker.com/subscription/desktop-license/)
- [Microsoft – Azure AD agora é Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/new-name)
- [Microsoft – Conta gratuita do Azure](https://azure.microsoft.com/free/)
- [HashiCorp – Adoção da Business Source License (2023)](https://www.hashicorp.com/blog/hashicorp-adopts-business-source-license)
- [OpenTofu – site oficial](https://opentofu.org)
- [Google – Site Reliability Engineering (livro gratuito, capítulo de monitoramento)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Banco Central – Resolução CMN 4.893/2021](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?tipo=Resolu%C3%A7%C3%A3o%20CMN&numero=4893)
- [Python – Documentação oficial](https://docs.python.org/pt-br/3/)
- [GitLab – Documentação do GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [Istio – Documentação oficial](https://istio.io/latest/docs/)
- [Linkerd – Documentação oficial](https://linkerd.io/2/overview/)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)
- [Google – SRE Book: Being On-Call](https://sre.google/sre-book/being-on-call/)
- [Atlassian – The Evolution of IT Operations and Opsgenie](https://www.atlassian.com/blog/company-news/evolution-of-it-operations)
- [Axelos – ITIL 4](https://www.axelos.com/certifications/itil-service-management/itil-4)
- [systemd – Documentação oficial](https://systemd.io/)
- [Linux man-pages – namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Linux man-pages – cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html)

Os demais conceitos são conhecimento geral estável da área, sem fonte específica.
