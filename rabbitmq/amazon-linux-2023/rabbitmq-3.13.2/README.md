# RabbitMQ 3.13.2 + Erlang/OTP 26.2.2 — Amazon Linux 2023

Runbook de instalação nativa em laboratório, com RPMs históricos assinados. Não utiliza Docker, Bitnami, compilação manual ou bypass de dependências.

> **Atenção:** reprodução de versões legadas para estudo e compatibilidade. Erlang EL9 e RabbitMQ EL8 foram instalados em AL2023 x86_64 e passaram pelos testes iniciais abaixo. Isso não comprova suporte oficial a esta combinação nem aprovação para produção. Avalie vulnerabilidades, suporte, TLS, requisitos da aplicação e testes de mensageria antes de qualquer implantação real.

## 1. Ambiente validado

| Componente | Valor |
|---|---|
| SO | Amazon Linux 2023.12.20261210 |
| Arquitetura | x86_64 |
| RAM | 3,8 GiB |
| glibc | 2.34 |
| OpenSSL | 3.5.8 |
| Erlang | 26.2.2-1.el9.x86_64 |
| RabbitMQ | 3.13.2-1.el8.noarch |

## 2. Preparação do ambiente

```bash
cat /etc/os-release
uname -m
free -h
sudo hostnamectl set-hostname al2023-rabbitmq01
sudo vim /etc/hosts
```

Preserve as entradas existentes. Em um laboratório de nó único, acrescente:

```text
127.0.1.1 al2023-rabbitmq01
```

Para cluster, utilize resolução consistente e endereços alcançáveis entre os nós; não replique esse mapeamento de loopback para nomes remotos.

```bash
hostname
getent ahostsv4 al2023-rabbitmq01
ip -br a
sudo dnf repolist
rpm -qa | grep -Ei 'erlang|rabbitmq'
sudo dnf list --showduplicates erlang rabbitmq-server
sudo dnf search erlang
openssl version
rpm -q openssl-libs glibc
```

Resultado observado: os repositórios nativos habilitados (`amazonlinux` e `kernel-livepatch`) não retornaram os pacotes procurados. A consulta por IPv4 retornou 127.0.1.1.

## 3. Download dos RPMs históricos

```bash
mkdir -p ~/rabbitmq-lab
cd ~/rabbitmq-lab
curl -fLO https://github.com/rabbitmq/erlang-rpm/releases/download/v26.2.2/erlang-26.2.2-1.el9.x86_64.rpm
curl -fLO https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.13.2/rabbitmq-server-3.13.2-1.el8.noarch.rpm
curl -fLO https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.13.2/rabbitmq-server-3.13.2-1.el8.noarch.rpm.asc
ls -lh
```

Os RPMs somaram aproximadamente 39 MiB. A assinatura destacada `.asc` foi baixada; a verificação efetivamente realizada foi a das assinaturas incorporadas aos dois RPMs, na próxima etapa.

## 4. Autenticidade e integridade

```bash
curl -fLO https://github.com/rabbitmq/signing-keys/releases/download/3.0/rabbitmq-release-signing-key.asc
gpg --show-keys --with-fingerprint rabbitmq-release-signing-key.asc
```

Fingerprint esperado da chave utilizada no laboratório:

```text
0A9A F211 5F46 87BD 2980  3A20 6B73 A36E 6026 DFCA
```

Somente prossiga após conferir a fingerprint com a referência oficial. Interrompa se houver assinatura ausente, inválida ou chave inesperada.

```bash
sudo rpm --import rabbitmq-release-signing-key.asc
rpm -Kv erlang-26.2.2-1.el9.x86_64.rpm
rpm -Kv rabbitmq-server-3.13.2-1.el8.noarch.rpm
```

Resultado observado: ambas as assinaturas RSA com chave `6026dfca` retornaram `OK`, assim como os digests do cabeçalho e payload.

## 5. Dependências e prévia da transação

```bash
rpm -qpR erlang-26.2.2-1.el9.x86_64.rpm
rpm -qpR rabbitmq-server-3.13.2-1.el8.noarch.rpm
sudo dnf install --assumeno \
  ./erlang-26.2.2-1.el9.x86_64.rpm \
  ./rabbitmq-server-3.13.2-1.el8.noarch.rpm
```

Dependências relevantes observadas no Erlang: GLIBC_2.34, libcrypto.so.3 (OPENSSL_3.0.0), GLIBCXX_3.4.29 e libsystemd. O RabbitMQ declara Erlang >= 26.0 e < 27.0, além de logrotate e systemd.

A prévia retornou `Dependencies resolved`, apenas dois pacotes para instalar, 39 M de download local e 59 M de espaço instalado. `Operation aborted` é esperado devido a `--assumeno`.

## 6. Instalação definitiva

```bash
sudo dnf install -y \
  ./erlang-26.2.2-1.el9.x86_64.rpm \
  ./rabbitmq-server-3.13.2-1.el8.noarch.rpm
rpm -q erlang rabbitmq-server
```

Saída observada:

```text
erlang-26.2.2-1.el9.x86_64
rabbitmq-server-3.13.2-1.el8.noarch
```

A transação e seus testes terminaram com `Complete!`, sem `--nodeps`, `--force` ou `--nogpgcheck`.

## 7. Validação do Erlang e SSL

```bash
cat /usr/lib64/erlang/releases/26/OTP_VERSION
erl -noshell -eval 'io:format("OTP: ~p~n", [erlang:system_info(otp_release)]), io:format("SSL: ~p~n", [application:ensure_all_started(ssl)]), halt().'
```

Resultado:

```text
26.2.2
OTP: "26"
SSL: {ok,[crypto,asn1,public_key,ssl]}
```

A inicialização das bibliotecas SSL não equivale a um teste de conexão TLS do broker.

## 8. Serviço systemd e broker

```bash
sudo systemctl enable --now rabbitmq-server
sudo systemctl status rabbitmq-server --no-pager
sudo rabbitmq-diagnostics ping
sudo rabbitmqctl version
```

Resultado observado: serviço `enabled` e `active (running)`, processo `beam.smp`, `Ping succeeded` e RabbitMQ `3.13.2`. Consumo inicial observado: 105,9 MiB, dois segundos após o início do serviço; não é benchmark de desempenho. O ping verifica o processo e seu registro no epmd, não publicação/consumo de mensagens.

## 9. Bloqueio das versões

```bash
sudo dnf install -y python3-dnf-plugin-versionlock
sudo dnf versionlock add erlang rabbitmq-server
sudo dnf versionlock list
```

Saída observada:

```text
erlang-0:26.2.2-1.el9.*
rabbitmq-server-0:3.13.2-1.el8.*
```

Isso restringe as versões nas transações DNF cobertas pelo plugin; não impede todas as formas de alteração manual. Revise o bloqueio quando houver atualizações de segurança. Para removê-lo em uma janela de manutenção planejada: `sudo dnf versionlock delete erlang rabbitmq-server` (não executado neste lab).

## 10. Management Plugin e listeners

```bash
sudo rabbitmq-plugins enable rabbitmq_management
sudo rabbitmq-plugins list -e
sudo rabbitmq-diagnostics listeners
```

Resultado observado:

```text
[e*] oauth2_client             3.13.2
[E*] rabbitmq_management       3.13.2
[e*] rabbitmq_management_agent 3.13.2
[e*] rabbitmq_web_dispatch     3.13.2
```

| Porta TCP | Protocolo | Finalidade |
|---|---|---|
| 5672 | AMQP | Mensageria |
| 15672 | HTTP | Interface e API de gerenciamento |
| 25672 | Clustering | Comunicação entre nós e CLI |

Os três listeners foram reportados na interface `[::]`. Isso não comprova acesso remoto pelo firewall ou autenticação pela interface web. Restrinja as portas à rede autorizada; não publique HTTP/AMQP sem TLS na internet.

## 11. Troubleshooting

- O aviso de tmpfiles sobre `/var/run/rabbitmq` (diretório legado) informou o redirecionamento para `/run/rabbitmq`; não impediu a inicialização. Não foi feita alteração no arquivo do fornecedor.
- Se o serviço não iniciar, examine `sudo journalctl -u rabbitmq-server -n 100 --no-pager`, `sudo systemctl status rabbitmq-server -l --no-pager` e `getent ahostsv4 $(hostname)`.
- Não force dependências ou desative verificação de assinatura caso a instalação falhe.

## 12. Checklist de evidências

- [x] Hostname e IPv4 local
- [x] Download dos RPMs exatos
- [x] Validação das assinaturas RPM
- [x] Resolução das dependências e instalação
- [x] Versão exata de Erlang e inicialização de crypto/SSL
- [x] Serviço ativo, habilitado, ping e versão do RabbitMQ
- [x] Versionlock do DNF
- [x] Plugins de gerenciamento e listeners
- [ ] Criação de usuário administrativo e teste de login
- [ ] Publicação e consumo de mensagens AMQP
- [ ] Conexão TLS e certificados
- [ ] Reinicialização da VM e persistência
- [ ] Cluster, recuperação, desempenho, revisão de segurança e homologação

## 13. Referências

- [RabbitMQ 3.13: instalação RPM](https://www.rabbitmq.com/docs/3.13/install-rpm)
- [RabbitMQ 3.13.2 — release](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.13.2)
- [Erlang RPM 26.2.2 — release](https://github.com/rabbitmq/erlang-rpm/releases/tag/v26.2.2)
- [RabbitMQ signing keys](https://github.com/rabbitmq/signing-keys)
- [Amazon Linux 2023](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html)
- [Lab equivalente no Ubuntu](../../ubuntu/rabbitmq-3.13.2/README.md)
