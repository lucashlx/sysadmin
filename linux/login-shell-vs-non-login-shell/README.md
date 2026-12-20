# Linux — Login Shell vs. Non-Login Shell

> Laboratório prático de administração Linux, executado em Debian com Bash em 20/12/2026.

**Objetivo:** compreender a diferença entre `sudo su`, `sudo su -`, `sudo -i` e `sudo -s`, investigar a inicialização do Bash e reproduzir falhas de aplicações causadas por variáveis de ambiente.

**Conclusão central:** ser root não significa possuir o ambiente correto para executar uma aplicação.

## Índice

1. [Conceitos fundamentais](#1-conceitos-fundamentais)
2. [Identidade e diretórios](#2-identidade-e-diretórios)
3. [Comparação de ambientes](#3-comparação-de-ambientes)
4. [Arquivos de inicialização](#4-arquivos-de-inicialização)
5. [Aplicação de laboratório](#5-aplicação-de-laboratório)
6. [Simulação de incidentes](#6-simulação-de-incidentes)
7. [Comparando sudo -i e sudo -s](#7-comparando-sudo--i-e-sudo--s)
8. [Interatividade](#8-interatividade)
9. [Aplicação corporativa e automação](#9-aplicação-corporativa-e-automação)
10. [Limpeza e conclusão](#10-limpeza-e-conclusão)
11. [Quando usar sudo su ou sudo su - na prática](#11-quando-usar-sudo-su-ou-sudo-su---na-prática)

## 1. Conceitos fundamentais

Uma shell é um interpretador de comandos. No Bash, a classificação de login é independente da identidade do usuário e da interatividade:

- **Login shell:** executa os arquivos de inicialização de login. Não implica necessariamente nova autenticação.
- **Non-login shell:** não executa automaticamente essa sequência de login, mas pode herdar variáveis ou carregar outros arquivos.
- **Interativa:** aceita comandos interativamente; a opção `i` aparece em `$-`.
- **Não interativa:** executa comandos ou scripts sem interatividade por padrão.

`sudo` executa comandos com a identidade autorizada pela política sudoers; `su` troca a identidade do usuário. Sem indicar outro usuário, ambos normalmente têm root como alvo, conforme a política local.

O hífen em `su -` equivale a `su --login`. Não concede privilégios adicionais ao root: muda a forma de inicialização.

## 2. Identidade e diretórios

Partindo de um usuário comum em seu próprio diretório, execute:

```bash
sudo su
whoami
id
pwd
echo "$HOME"
echo "$PWD"
echo "$0"
shopt login_shell
exit
```

Repita com `sudo su -`.

| Verificação | sudo su | sudo su - |
|---|---|---|
| whoami | root | root |
| UID efetivo | 0 | 0 |
| HOME | /root | /root |
| PWD | /home/lucas | /root |
| $0 | bash | -bash |
| login_shell | off | on |

Resultados observados no Debian do laboratório. HOME é o diretório pessoal; PWD é o diretório de trabalho. Não são a mesma coisa. O nome da shell pode variar, e o indicador mais direto no Bash é `shopt login_shell`.

## 3. Comparação de ambientes

Use arquivos privados em um diretório criado com mktemp, pois variáveis de ambiente podem conter credenciais. A partir da sessão do usuário comum:

```bash
labdir=$(mktemp -d)
sudo su -c 'env | sort' > "$labdir/non-login.txt"
sudo su - -c 'env | sort' > "$labdir/login.txt"
diff -u "$labdir/non-login.txt" "$labdir/login.txt"
```

**Atenção:** estes comandos com `-c` executam shells não interativas. Para reproduzir exatamente o teste original, entre separadamente em cada shell interativa e execute `env | sort` dentro dela. Use arquivos com permissões restritas (umask 077 e mktemp) e não publique valores sensíveis.

No diff original, o primeiro arquivo correspondia a sudo su; o segundo, a sudo su -. Linhas com `-` pertencem ao primeiro e com `+` ao segundo.

| Variável | sudo su | sudo su - |
|---|---|---|
| PWD | /home/lucas | /root |
| PATH (antes de instalar LABAPP) | Igual | Igual |
| LS_COLORS | Presente | Ausente |
| SUDO_USER, SUDO_UID, SUDO_GID, SUDO_HOME, SUDO_COMMAND | Presentes | Ausentes |
| XDG_DATA_DIRS | Ausente | Presente |

O desaparecimento das variáveis SUDO_* não apaga registros de auditoria. O PATH inicial observado em ambos foi:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Isso depende de sudoers (por exemplo, secure_path), su, PAM e dos arquivos de inicialização. Não é universal.

## 4. Arquivos de inicialização

Inspeção realizada como root:

```bash
ls -la /root/ | grep -E 'bash|profile'
cat -n /root/.profile
cat -n /root/.bashrc
cat -n /etc/profile
ls -la /etc/profile.d/
grep -rn 'XDG_DATA_DIRS' /etc/profile.d/
```

O Bash de login lê /etc/profile e depois o primeiro arquivo pessoal existente e legível entre ~/.bash_profile, ~/.bash_login e ~/.profile. No Debian testado, apenas ~/.profile existia entre esses três.

O /root/.profile continha:

```bash
if [ "$BASH" ]; then
    if [ -f ~/.bashrc ]; then
        . ~/.bashrc
    fi
fi
```

O ponto equivale a source no Bash: executa o arquivo na shell atual. O /root/.bashrc estava inteiramente comentado; suas opções de prompt, umask, dircolors e aliases não estavam ativas.

No /etc/profile, o Debian distingue UID 0 dos demais usuários para definir PATH. Também carrega /etc/bash.bashrc quando as condições de shell interativa são atendidas e percorre scripts .sh legíveis de /etc/profile.d. Esses scripts não precisam ser executáveis, pois são carregados com o ponto.

### Topologia de inicialização interativa observada

```mermaid
flowchart TD
    A["sudo su"] --> B["/etc/bash.bashrc"]
    B --> C["/root/.bashrc"]
    C --> D["root — /home/lucas"]
    E["sudo su -"] --> F["/etc/profile"]
    F --> G["/etc/bash.bashrc"]
    G --> H["/etc/profile.d/*.sh"]
    H --> I["/root/.profile"]
    I --> J["/root/.bashrc"]
    J --> K["root — /root"]
```

Fluxo específico do Debian testado, não uma regra universal de outras distribuições.

### Investigação de XDG_DATA_DIRS

O grep identificou /etc/profile.d/gnome-session_gnomerc.sh, com a atribuição e exportação de XDG_DATA_DIRS. O valor observado somente na login shell foi:

```text
/usr/share/gnome:/usr/local/share/:/usr/share/
```

A cadeia de carregamento pelo /etc/profile explica essa diferença. A origem exata de LS_COLORS não foi isolada; pode vir de herança ou outro arquivo de inicialização.

## 5. Aplicação de laboratório

> Execute em VM descartável. O arquivo em /etc/profile.d afeta futuras sessões de login de todos os usuários que leem /etc/profile. Não substitua arquivos ou diretórios já existentes. Confirme que /opt/labapp e /etc/profile.d/labapp.sh não existem antes de prosseguir.

O script [labapp.sh](scripts/labapp.sh) define:

```bash
export APP_HOME=/opt/labapp
export APP_ENV=production
export PATH="$APP_HOME/bin:$PATH"
```

O valor production é apenas um rótulo fictício. O script [labapp](scripts/labapp) imprime a identidade, diretório e variáveis, retornando 1 se o ambiente estiver incompleto.

A partir da pasta deste README:

```bash
# Verifique primeiro se os destinos estão livres.
sudo ls -ld /opt/labapp /etc/profile.d/labapp.sh
# Se ambos estiverem ausentes, prossiga:
sudo install -d -o root -g root -m 755 /opt/labapp/bin
sudo install -o root -g root -m 644 scripts/labapp.sh /etc/profile.d/labapp.sh
sudo install -o root -g root -m 755 scripts/labapp /opt/labapp/bin/labapp
```

Estrutura final:

```text
/etc/profile.d/labapp.sh
/opt/labapp/
└── bin/
    └── labapp
```

No teste original o executável recebeu modo 775; recomenda-se 755 para impedir escrita pelo grupo. Nenhuma mudança de permissão foi necessária para corrigir as falhas do ambiente. Manter o executável e seus diretórios sob controle administrativo é especialmente importante quando seu caminho é incluído no PATH do root.

## 6. Simulação de incidentes

Sempre retorne ao usuário original com exit entre os testes. Não aninhe sessões desnecessariamente.

### Cenário A — Login shell: sucesso

```bash
sudo su -
echo "$APP_HOME"
echo "$APP_ENV"
echo "$PATH"
shopt login_shell
labapp
exit
```

Resultado observado: APP_HOME=/opt/labapp, APP_ENV=production, PATH começando com /opt/labapp/bin, login_shell on, aplicação executada com sucesso.

### Cenário B — Non-login: comando não encontrado

```bash
sudo su
whoami
labapp
```

Resultado observado: root, seguido de `bash: labapp: comando não encontrado`. O executável não estava no PATH.

### Cenário C — Caminho absoluto: ambiente incompleto

Sem sair da sessão anterior:

```bash
/opt/labapp/bin/labapp
echo "$?"
```

O script inicia, porém APP_HOME e APP_ENV estão vazios. A mensagem observada foi `ERRO: Ambiente nao configurado!`. O código 1 é o retorno previsto pelo script; não foi registrado na captura original.

### Cenário D — Corrigindo o ambiente sem trocar de shell

```bash
source /etc/profile.d/labapp.sh
echo "$APP_HOME"
echo "$APP_ENV"
command -v labapp
shopt login_shell
labapp
exit
```

Resultado real: o executável passou a ser encontrado e executado, mantendo login_shell off e PWD=/home/lucas.

```mermaid
flowchart LR
    A["sudo su"] --> B["labapp: não encontrado"]
    B --> C["Caminho absoluto"]
    C --> D["Ambiente não configurado"]
    D --> E["source labapp.sh"]
    E --> F["Sucesso: login_shell off"]
```

O comando source não transforma uma shell em login shell. Ele executa o arquivo na shell atual; as variáveis exportadas são herdadas pelos processos filhos.

## 7. Comparando sudo -i e sudo -s

```bash
sudo -i
whoami
pwd
echo "$HOME"
echo "$0"
shopt login_shell
labapp
exit

sudo -s
whoami
pwd
echo "$HOME"
echo "$0"
shopt login_shell
labapp
exit
```

| Verificação | sudo su | sudo su - | sudo -i | sudo -s |
|---|---|---|---|---|
| Usuário | root | root | root | root |
| HOME | /root | /root | /root | /root |
| PWD inicial | /home/lucas | /root | /root | /home/lucas |
| Login | off | on | on | off |
| LABAPP automático | Não | Sim | Sim | Não |

O teste original de sudo -i partiu de uma sessão root que já havia carregado as variáveis. Seu status de login foi confirmado, mas para comparação rigorosa repita a partir do usuário comum. sudo -s e sudo su têm comportamento semelhante neste cenário; sudo -s usa a shell selecionada pelo sudo, enquanto su normalmente utiliza a shell do usuário alvo. Os pares não são internamente idênticos.

## 8. Interatividade

Em uma sessão sudo -s:

```bash
echo "$-"
shopt login_shell
bash -c 'echo "$-"; shopt login_shell'
bash -lc 'echo "$-"; shopt login_shell'
```

| Caso | Flags observadas | Interativa | Login |
|---|---|---|---|
| sudo -s | himBHs | Sim | Não |
| bash -c | hBc | Não | Não |
| bash -lc | hBc | Não | Sim |

O quarto caso é bash -l executado em um terminal interativo. A letra i em $- identifica a interatividade. Os flags completos podem variar.

## 9. Aplicação corporativa e automação

Um programa que funciona via SSH manualmente pode falhar via Ansible, AWX, systemd ou outra automação. Verifique identidade, localização do comando e ambiente antes de alterar permissões.

```bash
whoami
id
pwd
printf 'HOME=%s\nPATH=%s\n' "$HOME" "$PATH"
echo "$0"
echo "$-"
shopt login_shell
command -v labapp
type labapp
```

### Ansible/AWX

A elevação de privilégios não garante inicialização de login. Prefira caminho absoluto e variáveis explícitas:

```yaml
- name: Executar LABAPP com ambiente explícito
  ansible.builtin.command:
    cmd: /opt/labapp/bin/labapp
  become: true
  environment:
    APP_HOME: /opt/labapp
    APP_ENV: production
```

Alternativa quando existe necessidade deliberada do perfil de login:

```yaml
- name: Executar LABAPP em login shell
  ansible.builtin.command:
    argv:
      - /bin/bash
      - -lc
      - labapp
  become: true
```

Exemplos didáticos, não executados no laboratório. Para systemd, declare Environment= ou EnvironmentFile= na unidade, em vez de depender de /etc/profile.d. Não armazene segredos em perfis globais.

### Escolha do comando

| Necessidade | Comando |
|---|---|
| Uma operação administrativa | sudo comando |
| Ambiente de login do root | sudo -i |
| Shell privilegiada mantendo diretório atual | sudo -s |
| Ambiente de login de um usuário de serviço | sudo -iu mqm |
| Carregar configuração confiável na shell atual | source arquivo.sh |
| Comando não interativo de login | bash -lc 'comando' |

Prefira sudo por comando quando possível, seguindo o princípio de menor privilégio. Uma sessão root não necessariamente oferece auditoria individual de todos os comandos internos.

## 10. Limpeza e conclusão

Remova apenas os arquivos criados especificamente para este laboratório. Não execute se os destinos já existiam antes.

```bash
sudo rm -- /etc/profile.d/labapp.sh /opt/labapp/bin/labapp
sudo rmdir -- /opt/labapp/bin /opt/labapp
# Se você criou o diretório temporário do passo 3:
rm -- "$labdir/non-login.txt" "$labdir/login.txt"
rmdir -- "$labdir"
```

No teste original foram criados /tmp/login-shell.txt e /tmp/non-login-shell.txt; remova-os se ainda existirem e forem seus arquivos de teste. Saia das shells abertas para descartar as variáveis carregadas. A limpeza da VM original não foi confirmada.

**Conclusão:** sudo su e sudo su - não concedem níveis diferentes de privilégio ao root. A diferença fundamental é a inicialização de login, o diretório inicial e o ambiente resultante. A aplicação depende das variáveis necessárias, e não necessariamente de uma login shell.

Consulte também [resultados experimentais](RESULTADOS.md).

## 11. Quando usar sudo su ou sudo su - na prática

**Não existe um comando universalmente melhor.** A escolha depende do diretório de trabalho e do ambiente de execução necessários. Os exemplos abaixo são cenários didáticos de administração Linux, complementares aos testes realizados no Debian.

### 11.1. Quando utilizar sudo su (ou sudo -s)

Use uma non-login shell quando precisar de uma sessão administrativa mantendo o diretório atual, sem executar automaticamente a sequência de inicialização de login.

**Cenário A — Investigação de logs do Tomcat**

```bash
cd /var/log/tomcat/
sudo su
pwd
tail -f catalina.out
exit
```

O diretório de trabalho permanece em /var/log/tomcat/ se o acesso e os caminhos existirem. Para uma operação pontual, prefira `sudo tail -f /var/log/tomcat/catalina.out`. Os caminhos de logs variam conforme a instalação.

**Cenário B — Administração de arquivos de configuração**

```bash
cd /opt/aplicacao/config/
sudo -s
ls -lah
vim application.conf
exit
```

Uma sessão administrativa mantém o diretório de trabalho inicial. Se a necessidade for somente editar um arquivo, prefira `sudoedit /opt/aplicacao/config/application.conf`, quando autorizado. Em produção, valide a configuração e siga o processo de mudança antes de aplicar alterações.

**Cenário C — Troubleshooting controlado do ambiente**

```bash
sudo su
command -v labapp
source /etc/profile.d/labapp.sh
command -v labapp
shopt login_shell
labapp
exit
```

No laboratório, a aplicação passou a funcionar sem transformar a shell em login shell. Carregar apenas a configuração necessária ajuda a identificar a dependência responsável pela falha. Uma non-login shell não é necessariamente um ambiente limpo: pode herdar variáveis e executar arquivos de inicialização interativos. Use source somente em arquivos confiáveis, especialmente como root.

### 11.2. Quando utilizar sudo su - (ou sudo -i)

Use uma login shell quando precisar do ambiente de login do usuário de destino, incluindo as configurações globais e pessoais que ele normalmente carrega.

**Cenário D — Administração de IBM MQ**

```bash
sudo su - mqm
whoami
pwd
dspmq
dspmqver
exit
```

Alternativa direta, conforme autorização sudoers:

```bash
sudo -iu mqm
```

O ambiente de login pode disponibilizar caminhos e variáveis de MQ, caso estejam configurados para o usuário. A disponibilidade e autorização dos comandos dependem da instalação; o perfil de login não substitui a configuração específica do produto.

**Cenário E — Aplicação Java**

Exemplo hipotético de um perfil em /etc/profile.d/java.sh:

```bash
export JAVA_HOME=/opt/java/jdk-21
export PATH="$JAVA_HOME/bin:$PATH"
```

Validação:

```bash
sudo -i
echo "$JAVA_HOME"
command -v java
java -version
exit
```

Se esse perfil existir e for carregado, a sessão de login disponibilizará suas configurações. O caminho deve corresponder à instalação real. Para serviços systemd, defina o ambiente explicitamente na unidade, sem depender de perfis de login.

**Cenário F — Administração geral**

```bash
sudo -i
whoami
pwd
shopt login_shell
exit
```

Útil quando várias atividades administrativas exigem o ambiente de login do root. Não é necessário abrir uma sessão root para toda operação.

### 11.3. Matriz de decisão

| Necessidade | Comando preferencial |
|---|---|
| Consultar um log protegido | sudo tail -f /caminho/do/log |
| Editar um arquivo protegido | sudoedit /caminho/do/arquivo |
| Várias operações no diretório atual | sudo -s ou sudo su |
| Inicializar o ambiente de login do root | sudo -i ou sudo su - |
| Administração como mqm | sudo -iu mqm |
| Administração como oracle | sudo -iu oracle |
| Reiniciar um serviço autorizado | sudo systemctl restart named |
| Instalar um pacote no Debian | sudo apt install pacote |
| Carregar apenas uma configuração conhecida | source arquivo.sh |
| Automação Ansible/AWX | become: true, caminho absoluto e environment explícito |

### 11.4. Fluxograma de decisão

```mermaid
flowchart TD
    A["Preciso realizar uma operação administrativa"] --> B{"Basta um comando?"}
    B -->|Sim| C["sudo comando ou sudoedit"]
    B -->|Não| D{"Preciso do ambiente de login?"}
    D -->|Sim| E["sudo -i ou sudo -iu usuario"]
    D -->|Não| F["sudo -s"]
    E --> G["Validar identidade e ambiente"]
    F --> G
```

### 11.5. Segurança, auditoria e boas práticas

- Não confunda privilégios administrativos com ambiente de execução: os testes do LABAPP demonstram a diferença.
- sudo su - reinicializa grande parte do ambiente, mas não é automaticamente mais seguro em todos os cenários. Arquivos de login também executam código; mantenha-os confiáveis e protegidos contra escrita não autorizada.
- Prefira sudo por comando e permissões específicas quando possível. Isso favorece o menor privilégio e a auditoria. Os comandos executados dentro de uma shell root não são necessariamente registrados individualmente pelo sudo; depende da configuração de auditoria.
- sudo -i e sudo -s evitam combinar dois programas para iniciar uma shell, mas não são substitutos internamente idênticos de sudo su - e sudo su. A escolha da shell, o ambiente, PAM e as políticas podem variar.
- Em automação, declare o ambiente necessário explicitamente em vez de depender de uma sessão de login.

**Regra de bolso:** use sudo comando para uma ação; sudo -s para várias ações mantendo o diretório atual; sudo -i para o ambiente de login do root; sudo -iu usuario para o ambiente de login de outro usuário. Use sudo su e sudo su - quando o comportamento específico de su for desejado. A escolha depende da tarefa, não de uma hierarquia de segurança ou privilégio entre as shells.

### Referências locais para aprofundamento

- `man bash` — INVOCATION e arquivos de inicialização.
- `man su` — opção --login.
- `man sudo` e `man sudoers` — opções -i, -s e política de ambiente.
- `man run-parts` — seleção de scripts.
