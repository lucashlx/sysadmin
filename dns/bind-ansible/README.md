# Provisionamento de DNS BIND com Ansible — Rocky Linux

**Laboratório pessoal — fase 1 (15/12/2026), fase 2 validada em 20/12/2026.**

> Status atualizado: consulte a seção Fase 2 ao final para a baseline HA e o plano AWX. As seções iniciais registram a evolução histórica.

Objetivo: provisionar um resolvedor DNS a partir de uma VM Rocky Linux, mantendo o endereçamento IP manual e as configurações do BIND como arquivos estáticos em `roles/bind/files/`. O código é reutilizável para um segundo servidor. Não representa configuração de produção.

## 1. Ambiente e topologia

| Componente | Ambiente |
|---|---|
| Controller | macOS, Ansible 13.4 / ansible-core 2.20.3, Python 3.14 |
| DNS01 | Rocky Linux 10.3 x86_64, Python 3.12, BIND 9.18.33 |
| Hypervisor | VMware Workstation no Windows, VMnet0 em bridge |
| DNS02 | Planejado, ainda não provisionado |
| Transporte de automação | SSH com chave Ed25519 dedicada, sudo |

```mermaid
flowchart TD
    A[Mac - Ansible Controller e cliente DNS] -->|SSH TCP 22| B[DNS01 - Rocky Linux]
    A -->|DNS TCP e UDP 53| B
    B --> C[Cloudflare 1.1.1.1]
    B --> D[Google 8.8.8.8]
```

Os exemplos abaixo usam a rede reservada para documentação 192.0.2.0/24, substituindo o endereçamento residencial real. Ajuste o IP do inventário, listen-on e ACL para sua rede. Configure IP estático ou reserva DHCP antes de disponibilizar o serviço. Não publique credenciais, chaves privadas ou configurações corporativas.

### Bootstrap da rede

No console da VM, identifique o perfil e os dados de rede:

```bash
ip -br a
ip route
nmcli connection show
nmcli -f IP4.ADDRESS,IP4.GATEWAY,IP4.DNS device show ens160
```

Em VMware, bridge permite acesso direto do Mac à VM na LAN; NAT de um host Windows não é acessível diretamente de outro host por padrão. Se a bridge selecionar um adaptador virtual errado, abra Edit > Virtual Network Editor > Change Settings > VMnet0 e selecione a placa física correta. Ao mudar de rede, limpe endereços estáticos residuais e reative a conexão pelo console. Não confunda `brd` com IP atribuído.

Exemplo de configuração manual (endereços ilustrativos, confirme gateway e disponibilidade):

```bash
sudo nmcli connection modify ens160 \
  ipv4.addresses 192.0.2.105/24 ipv4.gateway 192.0.2.1 \
  ipv4.dns 192.0.2.1 ipv4.method manual connection.autoconnect yes
sudo nmcli connection up ens160
```

Pré-requisitos no servidor:

```bash
systemctl is-active sshd
systemctl is-enabled sshd
python3 --version
sudo -l
```

## 2. Controller e autenticação

No Mac, instale Ansible se necessário (Homebrew), confira a versão e crie uma chave exclusiva:

```bash
brew install ansible
ansible --version
ssh-keygen -t ed25519 -C "ansible-lab" -f ~/.ssh/id_ed25519_ansible
ssh-copy-id -i ~/.ssh/id_ed25519_ansible.pub usuario@192.0.2.105
ssh -i ~/.ssh/id_ed25519_ansible -o IdentitiesOnly=yes usuario@192.0.2.105
```

Use uma passphrase e ssh-agent quando apropriado. Verifique a identidade SSH do servidor. Nunca copie a chave privada para o servidor ou repositório. Substitua `usuario` pelo usuário de gerenciamento real.

## 3. Estrutura

```text
dns-ansible/
├── ansible.cfg
├── site.yml
├── inventory/
│   └── hosts.yml
└── roles/
    ├── common/
    │   └── tasks/main.yml
    └── bind/
        ├── defaults/main.yml
        ├── files/named.conf
        ├── tasks/main.yml
        └── handlers/main.yml
```

```bash
mkdir -p ~/labs/dns-ansible/inventory
cd ~/labs/dns-ansible
mkdir -p roles
ansible-galaxy role init roles/common
ansible-galaxy role init roles/bind
ansible-galaxy collection list ansible.posix
# Se ausente:
# ansible-galaxy collection install ansible.posix
```

### ansible.cfg

```ini
[defaults]
inventory = ./inventory/hosts.yml
host_key_checking = True
interpreter_python = auto_silent
```

### inventory/hosts.yml

```yaml
all:
  children:
    dns:
      hosts:
        dns01:
          ansible_host: 192.0.2.105
      vars:
        ansible_user: usuario
        ansible_ssh_private_key_file: ~/.ssh/id_ed25519_ansible
```

```bash
ansible-inventory --graph
ansible dns -m ansible.builtin.ping
```

O ping do Ansible verifica SSH, autenticação e execução de Python; não é ICMP.

### site.yml

```yaml
---
- name: Provisionamento dos servidores DNS
  hosts: dns
  become: true
  gather_facts: true
  roles:
    - common
    - bind
```

### roles/common/tasks/main.yml

```yaml
---
- name: Configurar hostname do servidor
  ansible.builtin.hostname:
    name: "{{ inventory_hostname }}"
```

### roles/bind/defaults/main.yml

```yaml
---
bind_packages:
  - bind
  - bind-utils
bind_service: named
bind_config_file: /etc/named.conf
```

A role foi inicialmente estudada com variáveis de porta, IPv6, ACL e recursividade em defaults/group_vars. Elas não são consumidas pelo arquivo estático e foram omitidas deste exemplo final para evitar configuração duplicada. Defaults possuem precedência inferior a group_vars e host_vars. A role implementa o como; inventário e variáveis definem onde e com quais parâmetros.

## 4. Configuração estática do BIND

### roles/bind/files/named.conf

Partimos do arquivo original do pacote Rocky Linux, preservando suas diretivas de integração (política criptográfica, caminhos de PID, logging e includes). A ACL limita consultas e recursão à rede autorizada; IPv6 não recebe consultas DNS neste exemplo. O arquivo abaixo é a versão documentada com IPs de exemplo.

```conf
// Arquivo gerenciado pelo Ansible.
// Nao editar manualmente no servidor.
acl trusted_clients {
    127.0.0.1/32;
    192.0.2.0/24;
};

options {
    listen-on port 53 { 127.0.0.1; 192.0.2.105; };
    listen-on-v6 { none; };

    directory "/var/named";
    dump-file "/var/named/data/cache_dump.db";
    statistics-file "/var/named/data/named_stats.txt";
    memstatistics-file "/var/named/data/named_mem_stats.txt";
    secroots-file "/var/named/data/named.secroots";
    recursing-file "/var/named/data/named.recursing";

    allow-query { trusted_clients; };
    allow-recursion { trusted_clients; };
    allow-query-cache { trusted_clients; };

    recursion yes;
    dnssec-validation yes;
    managed-keys-directory "/var/named/dynamic";
    geoip-directory "/usr/share/GeoIP";

    pid-file "/run/named/named.pid";
    session-keyfile "/run/named/session.key";

    include "/etc/crypto-policies/back-ends/bind.config";

    forwarders {
        1.1.1.1;
        8.8.8.8;
    };
    forward only;
};

logging {
    channel default_debug {
        file "data/named.run";
        severity dynamic;
    };
};

zone "." IN {
    type hint;
    file "named.ca";
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
```

`forward only` impede fallback para resolução iterativa direta quando os forwarders não respondem adequadamente; zonas locais e cache continuam disponíveis. `forward first` permite esse fallback. A ordem dos forwarders não estabelece um primário/secundário rígido. Em produção, use apenas upstreams aprovados.

### roles/bind/tasks/main.yml

```yaml
---
- name: Instalar pacotes do servidor DNS
  ansible.builtin.dnf:
    name: "{{ bind_packages }}"
    state: present

- name: Distribuir arquivo named.conf
  ansible.builtin.copy:
    src: named.conf
    dest: "{{ bind_config_file }}"
    owner: root
    group: named
    mode: '0640'
    backup: true
    validate: '/usr/sbin/named-checkconf %s'
  notify: Recarregar servico DNS

- name: Iniciar e habilitar o servico DNS
  ansible.builtin.systemd_service:
    name: "{{ bind_service }}"
    state: started
    enabled: true

- name: Liberar servico DNS no firewall
  ansible.posix.firewalld:
    service: dns
    zone: public
    permanent: true
    immediate: true
    state: enabled
```

A zona public correspondeu à interface ens160 no lab. Confirme `firewall-cmd --get-active-zones` antes de reutilizar. O firewalld deve estar instalado e ativo, com bindings Python disponíveis. O serviço dns libera TCP e UDP 53 na zona; em produção restrinja também as origens no firewall.

### roles/bind/handlers/main.yml

```yaml
---
- name: Recarregar servico DNS
  ansible.builtin.systemd_service:
    name: "{{ bind_service }}"
    state: reloaded
```

O copy busca automaticamente o arquivo em files/ e não renderiza Jinja2. A validação usa um arquivo temporário antes da substituição. O backup preserva a versão anterior; notify aciona o handler quando a tarefa muda. O handler executa ao final do play no fluxo atual, sem reload desnecessário quando o arquivo permanece igual. Backup não é rollback automático.

## 5. Execução e testes

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff -K
ansible-playbook site.yml --diff -K
ansible-playbook site.yml --diff -K
```

`--check` simula tarefas que suportam esse modo; não substitui a validação real. `--diff` mostra mudanças (evite usá-lo para segredos); `-K` pede senha de sudo, não senha SSH. A última execução testa idempotência.

```bash
ansible dns01 -m ansible.builtin.command -a "rpm -q bind bind-utils"
ansible dns01 -m ansible.builtin.command -a "named -v"
ansible dns01 -m ansible.builtin.command -a "/usr/sbin/named-checkconf" -b -K
ansible dns01 -m ansible.builtin.shell -a "ls -lh /etc/named.conf*" -b -K
ansible dns01 -m ansible.builtin.command -a "systemctl is-active named"
ansible dns01 -m ansible.builtin.command -a "systemctl is-enabled named"
ansible dns01 -m ansible.builtin.command -a "dig @127.0.0.1 www.google.com A"
dig @192.0.2.105 www.google.com A
dig @192.0.2.105 www.google.com A +tcp
```

O retorno `rc=0` de dig por si só não comprova resolução: examine o status DNS e ANSWER SECTION. O módulo command pode indicar changed mesmo em consultas somente leitura.

### Evidências obtidas

| Teste | Resultado observado |
|---|---|
| Instalação de pacotes | BIND e bind-utils 9.18.33-30.el10_3.1 |
| Backup de named.conf | Arquivo anterior de 1,7 KB preservado |
| named-checkconf | rc=0 |
| Serviço named | Inicializado e habilitado |
| Idempotência antes dos forwarders | ok=5 changed=0 unreachable=0 failed=0 |
| Simulação de alteração de forwarders | ok=6 changed=2 failed=0, handler notificado |
| Resolução local após mudança de forwarders | NOERROR, 8 registros, 30 ms |
| Consulta remota UDP | 8 registros, 34 ms |
| Consulta remota TCP | NOERROR, 8 registros, 17 ms |

Tempos são amostras individuais e podem refletir cache. O recap de aplicação dos forwarders e do firewall não foi registrado na conversa; os testes funcionais foram bem-sucedidos. A verificação final de idempotência após firewall ainda está pendente.

## 6. Troubleshooting registrado

- YAML com dois marcadores de início de documento (`---`): substituir o conteúdo gerado pela role em vez de anexar um segundo documento.
- SSH broken pipe e timeout: verificar IP, bridge, serviço SSH e TCP 22 antes de alterar o playbook.
- Tarefa hostname lenta: investigar resolução do hostname/FQDN; causa não comprovada.
- DNS SERVFAIL: logs apontaram `broken trust chain`. Consulta com `+cdflag` retornou NOERROR; consulta Cloudflare com `+dnssec` retornou NOERROR e AD; nova consulta Google retornou NOERROR sem alteração da configuração. A causa específica não foi comprovada. DNSSEC permaneceu habilitado.

```bash
ansible dns01 -m ansible.builtin.command -a "journalctl -u named -n 50 --no-pager" -b -K
ansible dns01 -m ansible.builtin.command -a "dig @127.0.0.1 www.google.com A +cdflag"
ansible dns01 -m ansible.builtin.command -a "dig @127.0.0.1 cloudflare.com A +dnssec"
```

CD desabilita a validação para a consulta de diagnóstico; AD indica dados autenticados. Não desabilitar DNSSEC globalmente como atalho. listen-on-v6 controla escuta, não necessariamente consultas de saída.

## 7. Próximas etapas

- [ ] Confirmar persistência do IP do DNS01 e idempotência completa (`changed=0` após firewall).
- [ ] Criar cenário isolado de encaminhamento condicional com domínio fictício `rsfn.test`, sem dados reais de rede financeira.
- [ ] Distribuir arquivo separado `named.rsfn.conf` em files/ e incluí-lo na configuração; validar ordem de distribuição e configuração completa.
- [ ] Criar servidor autoritativo de teste e zonas DNS; validar encaminhamento e falhas.
- [ ] Implementar rollback controlado e testes de saúde após reload.
- [ ] Provisionar DNS02 com IP e configuração de escuta próprios (arquivo estático específico por host ou arquivo comum deliberadamente revisado); validar redundância sem assumir replicação automática de forwarders.

A fase 1 está funcional. Este README reconstrói os arquivos a partir das etapas do laboratório; não é um checkout automático do diretório local do Mac.

---

# Fase 2 — Baseline DNS HA validada (20/12/2026)

As seções 1–7 preservam a fase histórica de provisionamento do primeiro DNS. Esta atualização substitui o status de DNS02 planejado: ambos os servidores foram provisionados e a replicação foi validada. Os exemplos de endereços e zonas nesta publicação são fictícios; a configuração executável do ambiente local deve ser versionada separadamente.

## Arquitetura atual

```mermaid
flowchart TD
    C[Controller Ansible] -->|Job exclusivo DNS01| P[DNS01 Primary]
    C -->|Job exclusivo DNS02| S[DNS02 Secondary]
    P -->|NOTIFY| S
    S -->|Consulta SOA e pedido AXFR ou IXFR| P
    P -->|Resposta de transferência| S
    P --> F[Forwarders globais]
    S --> F
```

- Dois servidores Rocky Linux 10.3, BIND 9.18.33, VMware bridge, SSH por chave e sudo.
- Ambos são resolvedores recursivos com ACL, validação DNSSEC e forwarders globais; DNS01 é Primary das duas zonas locais e DNS02 Secondary das duas.
- A configuração é estática, específica por host, com as declarações de zona diretamente no named.conf. Não há geração por Jinja nem dual-primary.
- Arquivos .db do Primary gerenciados por Ansible; cópias RAW e journals gerenciados pelo BIND.
- O playbook possui assert de um único host por execução. O deploy deve ser realizado em jobs separados, com validação entre eles. Isso não impede dois jobs concorrentes: controle operacional adicional é necessário.
- A integração com a RSFN é simulada; forward condicional por domínio ainda não foi implementado.

```text
roles/bind/files/
├── common/named.forwarders.conf
├── dns01/
│   ├── named.conf
│   └── zones/
│       ├── rsfn.test.db
│       └── ibbmq.example.test.db
└── dns02/named.conf
```

Nomes ilustrativos, não idênticos aos arquivos locais.

Proteção do playbook (trecho validado):

```yaml
hosts: dns
become: true
gather_facts: false
pre_tasks:
  - name: Validar execucao em apenas um servidor
    ansible.builtin.assert:
      that:
        - ansible_play_hosts_all | length == 1
      fail_msg: "Execucao bloqueada. Selecione apenas um servidor DNS."
  - name: Coletar facts do servidor
    ansible.builtin.setup:
roles:
  - common
  - bind
```

A role copia os forwarders comuns, os arquivos de zonas somente para DNS01 e o named.conf específico do host. Valida zonas com named-checkzone e a configuração com named-checkconf -z. O handler valida novamente e recarrega o serviço. Check mode não substitui a validação real; backup não é rollback automático.

## IXFR automático comprovado

Exemplo ilustrativo das diretivas aplicadas apenas à zona RSFN simulada no Primary:

```conf
zone "rsfn.test" IN {
    type primary;
    file "rsfn.test.db";
    ixfr-from-differences yes;
    journal "/var/named/dynamic/rsfn.test.jnl";
    max-ixfr-ratio unlimited;
    allow-transfer { 192.0.2.106; };
    notify yes;
    also-notify { 192.0.2.106; };
};
```

O journal foi criado automaticamente pelo BIND em diretório gravável com contexto SELinux named_cache_t, sem desativar SELinux nem alterar permissões. O limite unlimited foi escolhido exclusivamente para o experimento com zona pequena; não é recomendação de produção.

| Experimento | Resultado observado |
|---|---|
| Transferência inicial | AXFR |
| Registro alterado sem incremento de serial | Divergência; Secondary considerou zona atualizada |
| Serial incrementado sem histórico | AXFR-style IXFR (fallback) |
| Serial incrementado com histórico | IXFR efetivo e convergência |
| Leitura do journal | DEL do SOA e A antigos, ADD do SOA e A novos |
| AXFR anterior | 8 registros, 232 bytes |
| IXFR efetivo | 6 registros, 232 bytes |
| Consultas finais diretas | NOERROR, aa, serial e registro A iguais nos dois DNS |

O fluxo foi automático: alteração de arquivo e serial → deploy no Primary → reload → journal → NOTIFY → solicitação do Secondary → IXFR → validação. Não executamos rndc refresh ou retransfer nesse experimento. O incremento do serial não garante IXFR isoladamente; o histórico e demais condições devem permitir a transferência.

Comandos adicionais para estudo no Secondary (não executados nesse teste):

```bash
rndc refresh rsfn.test
rndc retransfer rsfn.test
rndc zonestatus rsfn.test
```

O primeiro antecipa a verificação; o segundo força nova transferência, não necessariamente incremental; o terceiro consulta o estado da zona.

## Checkpoint — configuração básica concluída

A baseline está funcional nos testes realizados, não homologada para produção. Um incidente de remoção acidental de uma declaração de zona foi detectado pelo diff e corrigido; validação sintática não garante a presença de zonas obrigatórias. A configuração e os registros das duas zonas foram recuperados e validados.

### Cenários operacionais reservados para retomada

- [ ] Refresh: observar a verificação periódica de serial.
- [ ] Retry: observar tentativas após falha de comunicação.
- [ ] Primary indisponível: testar respostas autoritativas do Secondary.
- [ ] Expire: medir o limite desde a última renovação bem-sucedida.
- [ ] Recuperação: verificar ressincronização.
- [ ] Secondary indisponível: alterar o Primary e recuperar o Secondary.
- [ ] Failover do resolvedor cliente.
- [ ] Ausência de histórico incremental: fallback em teste controlado.
- [ ] Restart: persistência das zonas e journals.
- [ ] Rollback: restaurar conteúdo com serial superior.
- [ ] Configuração inválida: testar proteções e recuperação.
- [ ] Cache e TTL: observar propagação e respostas em cache.

Ponto de retomada: etapa 33, inspeção de rndc zonestatus no Secondary, ambos os servidores online. SOA didático: refresh 60 s, retry 30 s, expire 600 s, TTL 300 s, negative TTL 60 s. Verificar intervalos efetivos do BIND antes de simular falhas. Snapshot das duas VMs recomendado, ainda não confirmado.

Pendências de arquitetura: forward condicional RSFN simulado, TSIG, validação de zonas obrigatórias e serial, rollback seguro, monitoramento, GMUD completa. O AWX passa a ser o foco imediato.

## Fase 3 — Integração com AWX (planejada)

Reutilizar o projeto Ansible existente, versionando a árvore executável real em repositório privado, sem chaves privadas, senhas, logs ou backups. Não usar diretamente os IPs de documentação deste README como inventário executável.

1. Conferir arquivos locais e publicar a baseline privada.
2. Configurar Organization, Inventory e Hosts no AWX; criar grupo dns.
3. Configurar credencial Machine (SSH e sudo) no AWX, não no Git. Remover caminho de chave SSH específico do Mac no inventário usado pelo AWX.
4. Criar Project Git e sincronizar; verificar conectividade do execution environment com os dois DNS e disponibilidade de ansible.posix.
5. Criar dois Job Templates com o mesmo playbook, limites fixos dns01 e dns02, sem execução simultânea. Manter assert de um host.
6. Validar conectividade e check/diff; executar individualmente e conferir a baseline antes do próximo servidor.

A integração AWX ainda não foi executada. O código local é a referência; esta publicação é documentação sanitizada, não uma cópia automática do projeto.
