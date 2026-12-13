# Laboratório BIND: dois primários com Ansible e Git

**Status:** planejado — execução prática pendente. Complemento ao laboratório Rocky Linux / RSFN simulado. Este guia não altera os servidores existentes.

## 1. Objetivos

- Distribuir uma mesma zona estática e não assinada para dois BIND 9.18 em Rocky Linux, ambos configurados como `primary`.
- Usar Git como fonte única de verdade e Ansible como mecanismo de entrega, sem AXFR/IXFR entre os primários.
- Demonstrar que, com a zona carregada e o serviço saudável, um primário continua respondendo mesmo sem comunicação com o outro ou com Git.
- Investigar divergência de serial, falhas parciais, idempotência e rollback.

## 2. Topologia (laboratório isolado)

| Componente | IP de exemplo | Papel |
|---|---|---|
| DNS01 | 192.168.46.144 | BIND primary |
| DNS02 | 192.168.46.151 | BIND primary |
| Controlador | VM Debian ou estação de administração | Git, Ansible, SSH e dig |

Zona nova: `dual.test`. Serviço fictício: `api.dual.test`. Manter `banco.test` e `infra.test` no modelo primary/secondary para comparação. Não utilizar domínios ou credenciais reais da RSFN.

```mermaid
flowchart TD
  G[Git: zona versionada] --> A[Controlador Ansible]
  A -->|SSH e validação| D1[DNS01 primary]
  A -->|SSH e validação| D2[DNS02 primary]
  C[Cliente DNS] --> D1
  C --> D2
```

O Git não faz parte do caminho de resolução. Ansible não sincroniza automaticamente sem uma execução. Não há eleição de primário, consenso ou garantia de atualização atômica entre hosts.

## 3. Pré-requisitos

- Dois Rocky Linux com BIND e bind-utils instalados, named ativo, TCP/UDP 53 acessível na rede do laboratório, ACL de consultas restrita à rede autorizada, SELinux Enforcing.
- SSH e sudo funcionais a partir do controlador; chave SSH e verificação de host key. Não armazenar senhas ou chaves no Git.
- Git, ansible-core e dig no controlador. Em Debian: `sudo apt install git ansible dnsutils`.
- Usar somente IPs reservados ou fora da faixa DHCP; ajustar o inventário caso a rede seja diferente.
- Snapshots das VMs antes da atividade. Não substituir /etc/named.conf integralmente.

## 4. Criar os arquivos de estudo

No controlador, criar um repositório de laboratório (ou subdiretório de um repositório existente), com esta estrutura:

```text
dual-primary/
├── inventory.ini
├── deploy.yml
└── files/
    └── dual.test.zone
```

### inventory.ini

```ini
[dns]
dns01 ansible_host=192.168.46.144
dns02 ansible_host=192.168.46.151

[dns:vars]
ansible_user=lucas
```

Ajustar o usuário conforme o ambiente.

### files/dual.test.zone

```dns
$TTL 300
@ IN SOA dns01.dual.test. admin.dual.test. (
    2026121301 ; serial
    300        ; refresh
    60         ; retry
    86400      ; expire
    300        ; negative TTL
)
@     IN NS    dns01.dual.test.
@     IN NS    dns02.dual.test.
dns01 IN A     192.168.46.144
dns02 IN A     192.168.46.151
api   IN A     192.168.46.210
portal IN CNAME api.dual.test.
```

O SOA é obrigatório mesmo em zonas primary. O campo MNAME é uma referência administrativa ao primário de origem; não implica que o DNS02 dependa dele para servir sua cópia primary. O Expire não controla o tempo de serviço dessas zonas primary.

## 5. Declarar a zona nos dois servidores (uma única vez)

Primeiro, em ambos, distribuir o arquivo de zona antes de ativar a declaração. No controlador:

```bash
ansible -i inventory.ini dns -m ping
ansible -i inventory.ini dns -b -m ansible.builtin.copy -a 'src=files/dual.test.zone dest=/var/named/dual.test.zone owner=root group=named mode=0640 validate="named-checkzone dual.test %s"' -K
ansible -i inventory.ini dns -b -m command -a 'restorecon /var/named/dual.test.zone' -K
```

Em cada DNS, fazer backup de /etc/named.conf e adicionar fora de options (não duplicar a zona):

```conf
zone "dual.test" IN {
    type primary;
    file "dual.test.zone";
    allow-transfer { none; };
    allow-update { none; };
    notify no;
};
```

Validar antes de carregar, um servidor por vez:

```bash
sudo named-checkconf -z && sudo rndc reconfig
sudo rndc zonestatus dual.test
dig @127.0.0.1 api.dual.test A +norecurse
```

Resultado esperado: `type: primary`, status NOERROR, flag aa e IP 192.168.46.210 em ambos. Se falhar, corrigir a configuração ou restaurar o backup antes de prosseguir.

## 6. Playbook de atualização (deploy.yml)

```yaml
---
- name: Distribuir zona dual.test versionada
  hosts: dns
  become: true
  gather_facts: false
  serial: 1
  any_errors_fatal: true

  vars:
    zone_name: dual.test
    zone_file: /var/named/dual.test.zone

  tasks:
    - name: Confirmar que a zona local já é primary
      ansible.builtin.command: "rndc zonestatus {{ zone_name }}"
      register: before
      changed_when: false
      failed_when: before.rc != 0 or 'type: primary' not in before.stdout

    - name: Distribuir somente arquivo de zona validado
      ansible.builtin.copy:
        src: files/dual.test.zone
        dest: "{{ zone_file }}"
        owner: root
        group: named
        mode: '0640'
        backup: true
        validate: "named-checkzone {{ zone_name }} %s"
      register: deployed

    - name: Restaurar contexto SELinux
      ansible.builtin.command: "restorecon {{ zone_file }}"
      changed_when: false

    - name: Validar todas as zonas primárias
      ansible.builtin.command: named-checkconf -z
      changed_when: false

    - name: Recarregar a zona quando o arquivo mudar
      ansible.builtin.command: "rndc reload {{ zone_name }}"
      when: deployed.changed

    - name: Consultar SOA local sem recursão
      ansible.builtin.command: "dig @127.0.0.1 {{ zone_name }} SOA +norecurse +noall +comments +answer"
      register: soa
      changed_when: false
      failed_when: soa.rc != 0 or 'status: NOERROR' not in soa.stdout or ' aa' not in soa.stdout

    - name: Exibir SOA para comparação
      ansible.builtin.debug:
        var: soa.stdout
```

Notas: serial: 1 é o tamanho do lote Ansible, não o serial SOA. O playbook pressupõe a configuração inicial realizada. A validação do copy evita instalar um arquivo de zona sintaticamente inválido; uma falha posterior ainda pode deixar o arquivo em disco divergente do conteúdo servido. O procedimento de recuperação está na seção 9. O playbook não faz rollback automático nem prova por si só igualdade de serial entre hosts; compare os resultados explicitamente. Se um reload falhar, corrija e execute um reload explícito, mesmo se copy não detectar mudança na próxima execução.

## 7. Fluxo Git e deploy

Na raiz do diretório de estudo, versionar os três arquivos em um repositório de laboratório. Não versionar backups, senhas, arquivos de chaves RNDC/TSIG ou informações de produção.

```bash
git init
git add inventory.ini deploy.yml files/dual.test.zone
git commit -m "Initial dual primary DNS lab"
ansible-playbook -i inventory.ini deploy.yml --syntax-check
ansible-playbook -i inventory.ini deploy.yml -K
```

Para uma mudança, editar a zona e incrementar o serial para 2026121302, mudando o IP da API para 192.168.46.220. Revisar o diff e registrar a mudança:

```bash
git diff
git add files/dual.test.zone
git commit -m "Update API record and SOA serial"
ansible-playbook -i inventory.ini deploy.yml -K
```

Em ambiente compartilhado: branch, revisão de PR, commit aprovado, execução controlada e verificação pós-deploy. Se houver remoto configurado, enviar o commit com git push. Não criar pipeline que publique automaticamente sem aprovação.

## 8. Testes e critérios de aceite

### 8.1 Igualdade dos registros e idempotência

```bash
for server in 192.168.46.144 192.168.46.151; do
  dig @"$server" dual.test SOA +norecurse +noall +comments +answer
  dig @"$server" api.dual.test A +norecurse +noall +comments +answer
done
ansible -i inventory.ini dns -b -m command -a 'sha256sum /var/named/dual.test.zone' -K
ansible-playbook -i inventory.ini deploy.yml -K
```

Esperado: mesmo serial, mesma resposta A e mesmo hash; segunda execução sem mudanças no arquivo. A flag aa deve aparecer nas respostas.

### 8.2 Indisponibilidade prolongada

Após confirmar a zona nos dois servidores, parar named apenas no DNS01 (VM exclusiva de laboratório; isso também afeta as outras zonas desse servidor):

```bash
sudo systemctl stop named
```

No cliente, consultar DNS02:

```bash
dig @192.168.46.151 api.dual.test A +norecurse
dig @192.168.46.151 dual.test SOA +norecurse
```

Esperado: NOERROR e aa enquanto DNS02 estiver saudável e a zona local válida, mesmo que o Expire do SOA tenha passado. Para uma demonstração rápida, alterar previamente o Expire da zona de teste para um valor curto, mantendo-o maior que Refresh e Retry (por exemplo, refresh 60, retry 30, expire 180), incrementar o serial e distribuir antes da falha. Aguardar além de 180 segundos e repetir a consulta. Não alterar o relógio da VM.

Comparar com uma zona secondary de laboratório com o mesmo Expire curto: após perder a fonte por esse período, a secondary deve deixar de servir autoritativamente a zona e normalmente retornar SERVFAIL. Não modificar o banco.test durante este teste sem planejamento. Restaurar o serviço ao terminar:

```bash
sudo systemctl start named
```

### 8.3 Divergência e recuperação

Com ambos os serviços ativos, aplicar nova versão somente ao DNS01:

```bash
ansible-playbook -i inventory.ini deploy.yml -K --limit dns01
```

Consultar os dois SOAs e registros A. Esperado: DNS02 conserva sua versão antiga e continua autoritativo. Não ocorre NOTIFY/AXFR/IXFR para sincronizar a zona dual-primary. Executar depois o playbook sem --limit, a partir do mesmo commit, e verificar a convergência.

### 8.4 Validação negativa

Em uma cópia local descartável, inserir registro A inválido. Rodar o playbook somente no DNS01. O copy deverá rejeitar o arquivo antes de instalá-lo; confirmar que a zona em serviço permanece intacta. Descartar a alteração inválida.

## 9. Recuperação e rollback

- Em falha de deploy, interromper novas mudanças, verificar logs (`journalctl -u named`), `named-checkconf -z`, `rndc zonestatus dual.test` e comparar SOA/hash de ambos.
- Recuperar o conteúdo do último commit funcional (por exemplo, git restore --source COMMIT -- files/dual.test.zone). Não simplesmente reaplicar o serial antigo: atribuir um serial novo, maior segundo a aritmética de serial DNS, para representar o rollback.
- Revisar, validar, fazer novo commit e reaplicar aos dois servidores. Se necessário, executar `sudo rndc reload dual.test` no servidor afetado.
- Verificar SOA, flag aa, registros críticos e hashes. Manter backup local do arquivo anterior.
- TTL continua valendo nos caches de clientes: restaurar a zona não invalida imediatamente caches externos.

## 10. Comparativo

| Critério | Primary/Secondary | Dois Primary + Ansible/Git |
|---|---|---|
| Origem dos dados | Primário de referência | Commit aprovado |
| Distribuição | AXFR/IXFR + refresh/NOTIFY | Deploy SSH |
| Expire no servidor que recebe dados | Sim | Não |
| Resposta após um ano isolado | Não, se expirou | Sim, se zona estática não assinada válida e serviço saudável |
| Divergência | Limitada pelos mecanismos de refresh/expire | Pode durar indefinidamente até novo deploy |
| Atualização durante falha de um host | Primário ou recuperação administrativa | Host acessível pode receber nova versão, mas há divergência |
| Rollback | Mudança no primário com novo serial | Novo commit e deploy com novo serial |
| DNSSEC | Assinaturas exigem gestão própria | Assinaturas também exigem gestão própria; podem expirar |

A arquitetura dual-primary aumenta independência na resolução, mas não garante atualizações consistentes ou disponibilidade de aplicações. Para produção, definir RTO/RPO, política de dados antigos, autoridade única de escrita, controles de acesso, monitoramento de serial e respostas, e estratégia de recuperação. Não confundir com multi-primary dinâmico, DNSSEC serve-stale ou replicação nativa.

## 11. Roteiro de estudo futuro

- [ ] Finalizar replicação nativa banco.test e infra.test.
- [ ] Concluir conditional forward RSFN simulado.
- [ ] Montar controlador Ansible e criar zona dual.test isolada.
- [ ] Validar deploy e idempotência.
- [ ] Simular isolamento além do Expire.
- [ ] Simular divergência de serial e falha parcial.
- [ ] Realizar rollback e comparar com AXFR/IXFR.
- [ ] Monitorar SOA/serial, hash e respostas AA no Zabbix.
- [ ] Documentar resultados reais (não confundir previsões com testes executados).

## Referências

- [BIND 9.18 ARM — Configuration reference](https://bind9.readthedocs.io/en/v9.18.34/reference.html)
- [BIND 9.18 — comandos administrativos](https://bind9.readthedocs.io/en/v9.18.25/manpages.html)
- [Ansible copy: validate e backup](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html)
- [Ansible: estratégias e serial](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_strategies.html)
- [RFC 1982 — serial number arithmetic](https://www.rfc-editor.org/rfc/rfc1982)
