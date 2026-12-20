# LAB 01 — AWX Operator no K3s (Ubuntu / VMware)

Instalação realizada e validada em 19/12/2026 (horário de Brasília). Objetivo: ambiente de estudo do AWX, integração posterior com Ansible, GitHub e DNS HA. Não é uma arquitetura de produção.

## Ambiente validado

| Componente | Valor |
|---|---|
| Hypervisor | VMware Workstation no Windows |
| SO | Ubuntu Server 24.04.5 LTS, x86_64 |
| Hostname | awx01 |
| Recursos | 8 vCPUs, 8 GiB RAM, disco 80 GiB |
| Filesystem | ext4, raiz 77 GiB após expansão LVM |
| Rede | Bridged, IPv4 estático 192.168.100.26/24 |
| Gateway / DNS | 192.168.100.1; DNS secundário 1.1.1.1 |
| K3s | v1.29.6+k3s2 |
| Runtime | containerd 1.7.17-k3s1 |
| Operator | 2.19.1 |
| AWX | 24.6.1 |
| PostgreSQL | 15, PVC 10Gi via local-path |
| Acesso | NodePort 30080, HTTP, rede local |

**Segurança:** versões históricas, Kubernetes 1.29 fora do suporte regular. Não exponha à internet nem utilize dados/credenciais de produção. Ajuste os IPs à sua rede, reserve o IP no DHCP ou exclua-o da faixa dinâmica (reserva não confirmada no lab). HTTPS, atualização de versões e backup ainda pendentes. O acesso HTTP não protege credenciais em trânsito. Prefira túnel SSH ou HTTPS em rede não confiável.

## Arquitetura

```mermaid
flowchart TD
  B[Windows / navegador] --> S[NodePort 30080]
  subgraph VM[Ubuntu awx01 / K3s single-node]
    O[AWX Operator] --> W[AWX Web]
    O --> T[AWX Task]
    O --> P[PostgreSQL 15]
    S --> W
    W --> P
    T --> P
    P --> V[PVC local-path 10Gi]
  end
  T -. integração futura .-> G[GitHub / servidores DNS]
```

## 1. Preparar a VM

Instalar Ubuntu Server 24.04 LTS com OpenSSH; ajustar CPU/RAM com VM desligada. Usar Bridged para acesso pela LAN. No teste, o modo NAT entregava inicialmente IP 192.168.46.157; após mudar para Bridged, DHCP entregou 192.168.100.26.

```bash
hostnamectl
free -h
nproc
lsblk
ip -br a
ip route
sudo pvs
sudo vgs
sudo lvs
df -hT /
```

O VG ubuntu-vg tinha 39 GiB livres e LV ubuntu-lv de 39 GiB. **Somente após validar os nomes e o espaço livre**, expandir o LV e o ext4 online:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo vgs
sudo lvs
df -hT /
```

Resultado: 77 GiB de filesystem, 67 GiB disponíveis, 9% usados. O VG ficou sem extents livres; se precisar de novos LVs ou snapshots LVM, não use 100% indiscriminadamente.

```bash
sudo hostnamectl set-hostname awx01
sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 awx01/' /etc/hosts
hostname -f
getent hosts awx01
```

### Rede estática

Confirmar interface, gateway e DNS com `sudo netplan get`, `ip route show default`, `resolvectl status ens33`. No lab o arquivo existente era 50-cloud-init.yaml. Fazer backup e impedir que cloud-init sobrescreva a configuração:

```bash
sudo cp -a /etc/netplan/50-cloud-init.yaml /root/netplan.bkp
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
sudo nano /etc/netplan/50-cloud-init.yaml
```

Exemplo utilizado (adaptar IP/interface à rede):

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.100.26/24
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        addresses:
          - 192.168.100.1
          - 1.1.1.1
```

Pelo console VMware, validar e confirmar a alteração com Enter se funcional:

```bash
sudo netplan generate
sudo netplan try
ip -br a
ip route
ping -c 3 192.168.100.1
getent hosts github.com
```

### Pacotes e swap

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget git vim jq ca-certificates bash-completion
swapon --show
cat /etc/fstab
sudo cp -a /etc/fstab /root/fstab.bkp
sudo swapoff -a
sudo sed -i '/^\/swap\.img[[:space:]]/s/^/#/' /etc/fstab
sudo systemctl daemon-reload
swapon --show
free -h
```

Swap desativado para simplificar o lab; arquivo mantido. Reiniciar e validar persistência. Snapshot recomendado: `01-ubuntu-pre-k3s` (criação não confirmada explicitamente).

## 2. Instalar K3s

Versão fixada para reproduzir a combinação histórica. Não é indicação para instalações novas de produção.

```bash
curl -fsSL https://get.k3s.io -o /tmp/install-k3s.sh
# Revisar o script antes de executá-lo com privilégios.
sudo env INSTALL_K3S_VERSION="v1.29.6+k3s2" \
  sh /tmp/install-k3s.sh server \
  --node-ip=192.168.100.26 \
  --write-kubeconfig-mode=600
sudo systemctl status k3s --no-pager
sudo k3s --version
sudo kubectl get nodes -o wide
sudo kubectl wait --for=condition=Available deployment --all -n kube-system --timeout=180s
sudo kubectl get pods -A
sudo kubectl get svc -A
sudo kubectl get storageclass
sudo kubectl top nodes
```

Node Ready; CoreDNS, Traefik, Metrics Server e local-path disponíveis. Pod CIDR padrão 10.42.0.0/16 e Service CIDR 10.43.0.0/16. Não foi necessário Docker separado. Kubeconfig administrativo mantido com acesso restrito (sudo).

## 3. Instalar AWX Operator

Os manifestos deste diretório já incluem a correção do incidente INC-001. Copie-os para o servidor ou clone o repositório e entre neste diretório.

```bash
sudo kubectl kustomize . > rendered-operator.yaml
grep '^kind:' rendered-operator.yaml | sort | uniq -c
grep -E '^[[:space:]]+image: quay.io/' rendered-operator.yaml
sudo kubectl apply -f rendered-operator.yaml
sudo kubectl get crd | grep awx
sudo kubectl rollout status deployment/awx-operator-controller-manager -n awx --timeout=300s
sudo kubectl get pods -n awx
```

Resultado: 16 recursos renderizados; namespace awx, 4 CRDs (AWX, AWXBackup, AWXRestore, AWXMeshIngress), RBAC e deployment 1/1. Pod 2/2 Running.

### INC-001 — ImagePullBackOff (resolvido)

Na instalação original, o pod ficou 1/2 com ImagePullBackOff. Eventos:

```text
Successfully pulled image "quay.io/ansible/awx-operator:2.19.1"
Failed to pull image "gcr.io/kubebuilder/kube-rbac-proxy:v0.15.0": not found
```

Diagnóstico:

```bash
sudo kubectl get events -n awx --sort-by=.lastTimestamp
sudo kubectl describe pods -n awx
sudo kubectl get deployment awx-operator-controller-manager -n awx -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" => "}{.image}{"\n"}{end}'
```

A imagem principal estava disponível; falhava a imagem auxiliar kube-rbac-proxy. Alteramos declarativamente o registry de gcr.io/kubebuilder/kube-rbac-proxy para quay.io/brancz/kube-rbac-proxy, mantendo v0.15.0 (ver kustomization.yaml). Renderizamos novamente, reaplicamos e validamos rollout. O pod foi substituído automaticamente e ficou 2/2 Running, zero restarts. Não houve reinstalação do K3s.

Também houve warning de ausência de redhat-operators-pull-secret; não impediu o download público da imagem principal nem a implantação final. Não criar credenciais fictícias para silenciá-lo.

## 4. Deploy do AWX

O arquivo awx.yaml solicita NodePort 30080 e PostgreSQL com PVC de 10Gi via local-path.

```bash
sudo kubectl apply --dry-run=server -f awx.yaml
sudo kubectl apply -f awx.yaml
sudo kubectl get awx -n awx
sudo kubectl get pods -n awx -w
# Ctrl+C encerra somente a observação.
```

Monitorar a reconciliação e a migração em sessões separadas:

```bash
sudo kubectl logs -n awx deployment/awx-operator-controller-manager -c awx-manager -f
sudo kubectl logs -n awx job/awx-migration-24.6.1 -f
sudo kubectl get jobs -n awx
sudo kubectl rollout status deployment/awx-task -n awx --timeout=300s
sudo kubectl get pods -n awx
sudo kubectl get deployments -n awx
sudo kubectl get statefulset -n awx
sudo kubectl get pvc -n awx
sudo kubectl get svc -n awx
```

Resultados observados:

| Recurso | Estado |
|---|---|
| Operator | 2/2 Running |
| PostgreSQL | 1/1 Running |
| AWX Web | 3/3 Running |
| AWX Task | 4/4 Running |
| Migration Job | 1/1 Completed em 96 s |
| PVC | Bound, 10Gi |
| awx-service | NodePort 80:30080/TCP |

Durante a inicialização, AWX Task passou por Init:0/2 e Init:1/2; os eventos confirmaram downloads bem-sucedidos de awx:24.6.1 e awx-ee:24.6.1. Nenhum novo erro observado. Os projetos usam EmptyDir no manifesto gerado, não armazenamento persistente próprio; o banco tem PVC. local-path é armazenamento local, sem HA; política Delete pode apagar dados ao excluir PVC. Os 10Gi são capacidade solicitada, não garantia de quota efetiva do diretório.

## 5. Primeiro acesso

```bash
curl -fsS http://192.168.100.26:30080/api/v2/ping/ | jq
sudo kubectl get secret awx-admin-password -n awx -o jsonpath='{.data.password}' | base64 -d
echo
```

Abrir http://192.168.100.26:30080 no navegador local; usuário admin e senha obtida pelo Secret. Não publicar a senha nem exportar secrets ao Git. Login e tela Settings confirmados por captura do navegador; saída do endpoint ping não foi registrada.

## 6. Métricas observadas

```bash
sudo kubectl top nodes
sudo kubectl top pods -n awx
```

| Métrica | Antes (K3s) | Após deploy |
|---|---:|---:|
| CPU | 76m | 1184m (14%) |
| RAM | 729 MiB (9%) | 3795 MiB (48%) |

Após deploy: AWX Web 1174 MiB; Task 1021 MiB; Operator 148 MiB; PostgreSQL 82 MiB. Medições instantâneas, não benchmark nem consumo estável. Recomendação: criar snapshot `02-awx-installed-working`; ainda não confirmado. Snapshot não substitui backup consistente do banco.

## 7. Próximos laboratórios

- [x] LAB 01 — Instalação do AWX no VMware, K3s, Operator e troubleshooting.
- [ ] LAB 02 — Organizations, Inventories, Hosts, Credentials, Projects e primeiro Job Template.
- [ ] LAB 03 — GitHub, sincronização SCM e execução de playbooks.
- [ ] LAB 04 — DNS HA: integração com dns01/dns02, configuração controlada e validação.
- [ ] LAB 05 — Workflows, aprovação, validação e rollback.
- [ ] LAB 06 — Execution Environments, collections e dependências.
- [ ] LAB 07 — Usuários, equipes, permissões e RBAC.
- [ ] LAB 08 — Backup e restore do AWX e PostgreSQL.
- [ ] LAB 09 — HTTPS, DNS, Ingress, Traefik e TLS.
- [ ] LAB 10 — Automatizar instalação via Ansible.

Próximo ponto de retomada: LAB 02, uma etapa por vez. Não executar alterações nos DNS existentes antes de preparar inventário, credenciais e testes.

## Referências

- [AWX Operator](https://ansible.readthedocs.io/projects/awx-operator/)
- [AWX Operator 2.19.1](https://github.com/ansible/awx-operator/tree/2.19.1)
- [K3s](https://docs.k3s.io/)
- [AWX on K3s — referência comunitária](https://github.com/kurokobo/awx-on-k3s)
- [Lab DNS HA](../../dns/bind-dual-primary-ansible-git/README.md)

Documentação baseada nas saídas reais do laboratório; os passos de backup, HTTPS e execução de jobs ainda não foram testados.
