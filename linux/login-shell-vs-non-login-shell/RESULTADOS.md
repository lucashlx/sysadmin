# Evidências do laboratório

Testes realizados em Debian/Bash em 20/12/2026. Transcrições seletivas das saídas reais, sem capturas de tela nem exportação integral do ambiente.

## Identidade e inicialização

```text
sudo su:
root
/home/lucas
/root
/home/lucas
bash
login_shell off

sudo su -:
root
/root
/root
/root
-bash
login_shell on
```

Ordem: whoami, pwd, HOME, PWD, $0 e shopt login_shell.

## Comparação de ambiente (trechos)

```diff
-PWD=/home/lucas
+PWD=/root
-SUDO_COMMAND=/usr/bin/su
-SUDO_HOME=/home/lucas
-SUDO_USER=lucas
+XDG_DATA_DIRS=/usr/share/gnome:/usr/local/share/:/usr/share/
```

LS_COLORS e outras variáveis SUDO_* também desapareceram na sessão de login. O PATH inicial era idêntico. O grep encontrou a atribuição de XDG_DATA_DIRS no script gnome-session_gnomerc.sh.

## LABAPP

### Login shell

```text
Usuario: root
Diretorio atual: /root
APP_HOME: /opt/labapp
APP_ENV: production
Aplicacao executada com sucesso!
```

### Non-login shell, nome do comando

```text
root
bash: labapp: comando não encontrado
```

### Non-login shell, caminho absoluto

```text
Usuario: root
Diretorio atual: /home/lucas
APP_HOME:
APP_ENV:
ERRO: Ambiente nao configurado!
```

### Após source /etc/profile.d/labapp.sh

```text
/opt/labapp
production
/opt/labapp/bin/labapp
login_shell off

Usuario: root
Diretorio atual: /home/lucas
APP_HOME: /opt/labapp
APP_ENV: production
Aplicacao executada com sucesso!
```

### sudo -i e sudo -s

sudo -i: root, /root, HOME=/root, -bash, login_shell on, LABAPP com sucesso. O teste foi feito a partir de outra sessão root já configurada.

sudo -s: root, /home/lucas, HOME=/root, /bin/bash, login_shell off, variáveis APP vazias e comando labapp não encontrado. Teste a partir do usuário comum.

## Interatividade

```text
sudo -s:   himBHs   login_shell off
bash -c:   hBc      login_shell off
bash -lc:  hBc      login_shell on
```

Todos os cenários funcionais foram observados. Limpeza da VM não confirmada. A origem exata de LS_COLORS não foi isolada. Exemplos Ansible e systemd do README são extensões didáticas.
