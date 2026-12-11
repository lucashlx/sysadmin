# RabbitMQ 3.13.2 + Erlang/OTP 26.2.2 on Ubuntu

Guia de instalação nativa do RabbitMQ em uma VM Ubuntu, sem Docker e sem Bitnami, com versões fixas dos pacotes.

## 1. Ambiente e escopo

| Componente | Versão / configuração |
|---|---|
| Sistema operacional | Ubuntu Server 26.04.1 LTS (resolute) |
| Arquitetura | amd64 (x86_64) |
| RabbitMQ | 3.13.2-1 |
| Erlang/OTP | 26.2.2 (pacote esl-erlang 1:26.2.2-1) |
| Gerenciamento | systemd |
| Virtualização | VMware Workstation |

**Resultado:** instalação, inicialização de SSL, serviço systemd, ping do broker, bloqueio das versões e Management Plugin validados em laboratório em dezembro de 2026. A criação do usuário administrativo e os testes de publicação e consumo abaixo são passos adicionais ainda não validados neste ambiente.

> **Atenção:** RabbitMQ 3.13.2 e Erlang 26.2.2 são versões antigas. A série RabbitMQ 3.13 não tem mais suporte comunitário. O pacote Erlang utilizado foi compilado para Ubuntu 22.04 (jammy), embora tenha iniciado com sucesso no Ubuntu 26.04 neste laboratório. Isso não implica homologação ou suporte oficial dessa combinação para produção. Avalie vulnerabilidades, atualizações, TLS, compatibilidade da aplicação e suporte antes de implantá-la.

## 2. Preparação do servidor

Execute em uma VM limpa, com acesso à internet e privilégios sudo. Não aplique sobre um broker existente como procedimento de downgrade.

```bash
cat /etc/os-release
uname -m
hostname
ip -br a
dpkg -l | grep -E 'erlang|rabbitmq'
```

Configure um hostname de laboratório (ajuste conforme necessário):

```bash
sudo hostnamectl set-hostname rabbitmq-lab01
sudo nano /etc/hosts
```

Atualize a entrada do hostname local, preservando as demais linhas:

```text
127.0.0.1 localhost
127.0.1.1 rabbitmq-lab01
```

```bash
hostname
getent hosts rabbitmq-lab01
```

## 3. Pré-requisitos e chave GPG

```bash
sudo apt update
sudo apt install -y curl gnupg ca-certificates apt-transport-https
```

Importe a chave de assinatura do RabbitMQ:

```bash
curl -1sLf "https://keys.openpgp.org/vks/v1/by-fingerprint/0A9AF2115F4687BD29803A206B73A36E6026DFCA" | sudo gpg --dearmor | sudo tee /usr/share/keyrings/com.rabbitmq.team.gpg > /dev/null

gpg --show-keys --with-fingerprint /usr/share/keyrings/com.rabbitmq.team.gpg
```

Fingerprint esperado (compare antes de prosseguir):

```text
0A9A F211 5F46 87BD 2980 3A20 6B73 A36E 6026 DFCA
```

## 4. Repositórios APT — consulta de versões

No laboratório, consultamos os repositórios do RabbitMQ para Ubuntu 24.04 (noble). Esta etapa registra a investigação realizada; não é necessária para baixar os dois DEBs específicos da seção seguinte. Não misture os repositórios gerais de versões diferentes do Ubuntu.

```bash
sudo nano /etc/apt/sources.list.d/rabbitmq.list
```

Conteúdo utilizado no laboratório:

```text
# Erlang/OTP
deb [arch=amd64 signed-by=/usr/share/keyrings/com.rabbitmq.team.gpg] https://deb1.rabbitmq.com/rabbitmq-erlang/ubuntu/noble noble main
deb [arch=amd64 signed-by=/usr/share/keyrings/com.rabbitmq.team.gpg] https://deb2.rabbitmq.com/rabbitmq-erlang/ubuntu/noble noble main

# RabbitMQ Server
deb [arch=amd64 signed-by=/usr/share/keyrings/com.rabbitmq.team.gpg] https://deb1.rabbitmq.com/rabbitmq-server/ubuntu/noble noble main
deb [arch=amd64 signed-by=/usr/share/keyrings/com.rabbitmq.team.gpg] https://deb2.rabbitmq.com/rabbitmq-server/ubuntu/noble noble main
```

```bash
sudo apt update
apt-cache madison rabbitmq-server | grep -F '3.13.2'
apt-cache madison erlang-base | grep -E '26\.2\.2-'
```

No teste, ambas as consultas ficaram sem resultado; por isso utilizamos pacotes históricos. A disponibilidade dos repositórios pode mudar. Não instale a versão candidata automaticamente.

## 5. Download dos pacotes específicos

```bash
mkdir -p ~/rabbitmq-lab
cd ~/rabbitmq-lab

curl -fL \
  "https://packagecloud.io/cloudamqp/erlang/packages/ubuntu/jammy/esl-erlang_26.2.2-1_amd64.deb/download.deb?distro_version_id=237" \
  -o esl-erlang_26.2.2-1_amd64.deb

curl -fLO https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.13.2/rabbitmq-server_3.13.2-1_all.deb

curl -fLO https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.13.2/rabbitmq-server_3.13.2-1_all.deb.asc

ls -lh
```

O Erlang vem de um repositório da CloudAMQP, em um pacote único (`esl-erlang`), e o RabbitMQ vem da release oficial do projeto.

## 6. Integridade e autenticidade

Valide o checksum do Erlang, comparado com o valor utilizado no laboratório:

```bash
echo "aac680cd2ad5fdba847cd8591fcae40ea8bf4fae317dd0958f705d1224a52cd9  esl-erlang_26.2.2-1_amd64.deb" | sha256sum -c -
```

Resultado observado: `esl-erlang_26.2.2-1_amd64.deb: OK`. O checksum verifica a integridade em relação ao valor esperado; não equivale à verificação de uma assinatura digital do Erlang.

Valide a assinatura digital do RabbitMQ:

```bash
gpgv --keyring /usr/share/keyrings/com.rabbitmq.team.gpg \
  rabbitmq-server_3.13.2-1_all.deb.asc \
  rabbitmq-server_3.13.2-1_all.deb
```

Resultado observado: `Good signature from "RabbitMQ Release Signing Key <info@rabbitmq.com>"`.

Interrompa o procedimento se qualquer verificação falhar.

## 7. Simular e executar a instalação

```bash
dpkg-deb -f esl-erlang_26.2.2-1_amd64.deb Depends
dpkg-deb -f rabbitmq-server_3.13.2-1_all.deb Depends

sudo apt-get -s install \
  ./esl-erlang_26.2.2-1_amd64.deb \
  ./rabbitmq-server_3.13.2-1_all.deb
```

Resultado observado: dois pacotes novos, zero atualizados e zero removidos. Verifique as versões e dependências antes de prosseguir.

```bash
sudo apt-get install -y \
  ./esl-erlang_26.2.2-1_amd64.deb \
  ./rabbitmq-server_3.13.2-1_all.deb
```

O APT apresentou um aviso de acesso aos arquivos locais pelo usuário `_apt`; a instalação terminou normalmente. Não é necessário relaxar as permissões do diretório pessoal.

## 8. Validar o serviço e as versões

```bash
dpkg -l esl-erlang rabbitmq-server

erl -noshell -eval 'io:format("OTP: ~p~n", [erlang:system_info(otp_release)]), io:format("SSL: ~p~n", [application:ensure_all_started(ssl)]), halt().'

sudo systemctl status rabbitmq-server --no-pager
sudo rabbitmq-diagnostics ping
sudo rabbitmqctl version
```

Resultados observados:

```text
ii  esl-erlang      1:26.2.2-1
ii  rabbitmq-server 3.13.2-1
OTP: "26"
SSL: {ok,[crypto,asn1,public_key,ssl]}
Active: active (running)
Ping succeeded
3.13.2
```

O serviço foi habilitado automaticamente na instalação. Se necessário, utilize `sudo systemctl enable --now rabbitmq-server`. O comando `ping` valida a comunicação com o processo, não o fluxo de mensagens.

## 9. Manter as versões fixas

```bash
sudo apt-mark hold esl-erlang rabbitmq-server
apt-mark showhold
```

Resultado observado:

```text
esl-erlang
rabbitmq-server
```

O bloqueio evita atualizações normais desses pacotes pelo APT. Não substitui um processo de avaliação de vulnerabilidades e atualização planejada. Para remover o bloqueio futuramente, use `sudo apt-mark unhold esl-erlang rabbitmq-server` após validar o plano de atualização.

## 10. Management Plugin

```bash
sudo rabbitmq-plugins enable rabbitmq_management
sudo rabbitmq-plugins list -e
sudo rabbitmq-diagnostics listeners
```

Plugins observados:

```text
[e*] oauth2_client             3.13.2
[E*] rabbitmq_management       3.13.2
[e*] rabbitmq_management_agent 3.13.2
[e*] rabbitmq_web_dispatch     3.13.2
```

| Porta TCP | Finalidade |
|---|---|
| 5672 | AMQP |
| 15672 | Management HTTP / API |
| 25672 | Comunicação entre nós e CLI |
| 4369 | EPMD (porta usual; não listada no diagnóstico de listeners acima) |

Mantenha as portas restritas à rede de laboratório. Não exponha os serviços sem TLS à internet.

## 11. Usuário administrativo (próximo passo)

Os comandos abaixo foram planejados, mas ainda não houve confirmação de execução no ambiente desta documentação.

```bash
sudo rabbitmqctl add_user admin
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
sudo rabbitmqctl list_users
sudo rabbitmqctl list_user_permissions admin
```

Informe uma senha forte quando solicitado; não publique credenciais no Git. Acesse `http://IP_DO_SERVIDOR:15672` apenas pela rede confiável do laboratório. O usuário `guest` possui restrição de acesso local por padrão. Em produção, use TLS e privilégios mínimos para os usuários das aplicações.

## 12. Troubleshooting

```bash
sudo journalctl -u rabbitmq-server -n 100 --no-pager
sudo rabbitmq-diagnostics status
sudo rabbitmq-diagnostics check_running
sudo rabbitmq-diagnostics check_local_alarms
sudo rabbitmq-diagnostics listeners
sudo ss -lntp
```

Diretórios usuais: `/etc/rabbitmq/` (configuração), `/var/lib/rabbitmq/` (dados) e `/var/log/rabbitmq/` (logs).

## 13. Checklist de validação

- [x] Download e verificação de integridade do Erlang
- [x] Verificação da assinatura do RabbitMQ
- [x] Simulação APT sem conflitos
- [x] Instalação das versões exatas
- [x] Inicialização das bibliotecas SSL
- [x] Serviço systemd ativo
- [x] Ping e versão do broker
- [x] Bloqueio das versões
- [x] Management Plugin e listeners
- [ ] Login administrativo via navegador
- [ ] Publicação e consumo AMQP
- [ ] Teste de TLS, persistência e reinicialização
- [ ] Homologação e avaliação de segurança para produção

## Referências

- [RabbitMQ 3.13 — Debian/Ubuntu installation](https://www.rabbitmq.com/docs/3.13/install-debian)
- [RabbitMQ 3.13 — Erlang compatibility](https://www.rabbitmq.com/docs/3.13/which-erlang)
- [RabbitMQ 3.13.2 — release](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.13.2)
- [CloudAMQP — pacote Erlang 26.2.2 para Ubuntu Jammy](https://packagecloud.io/cloudamqp/erlang/packages/ubuntu/jammy/esl-erlang_26.2.2-1_amd64.deb?distro_version_id=237)
- [RabbitMQ — release information](https://www.rabbitmq.com/release-information)