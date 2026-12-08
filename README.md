# Patroni tutorial

## Sobre

Este repositório tem por fim de forma didática, com teoria e prática servir
de tutorial de implementação de clusters Patroni em diferentes cenários.

## Laboratórios

![Tux](img/tux.png)

Visando abranger simulações de ambientes corporativos, todas máquinas
participantes dos ambientes a serem simulados serão Linux.  
E justamente pensando em ambientes corporativos, a parte prática poderá ser
feita utilizando tanto distros Linux baseadas em
[**Debian**](https://debian.org) ou [**Red Hat**](https://www.redhat.com).  

### Padrões

Cada máquina terá um usuário com poderes de `sudo`, o usuário `tux`.  

Cada comando terá um contexto: usuário `root`, usuário normal e prompt
interno.  
O contexto faz parte da linha de título do comando.  
Pode ou não ter uma saída como resultado, a qual será exibida logo após o
respectivo comando.


#### Usuário root [#]

**[#]** Instalar o vim:
```bash
# Debian
apt install -y vim

# Red Hat
dnf install -y vim
```


#### Usuário normal [$]

**[$]** Concectar ao banco de dados:
```bash
psql
```

#### Prompt interno [>]

**[>]** Concectar ao banco de dados:
```sql
SELECT version();
```
```
PostgreSQL 18.4 on x86_64-pc-linux-gnu, compiled by gcc (Ubuntu 13.3.0-6ubuntu2) 13.3.0, 64-bit
```

### Preparação

Para uma maior comodidade, é recomendável criar o ambiente em forma de
máquinas virtuais, sendo que uma delas será o modelo para todas seguintes.  

**[#]** Criação de /etc/hosts:
```bash
cat << EOF > /etc/hosts
127.0.0.1	localhost
127.0.1.1	myhost.patroni.mydomain	myhost

# Patroni cluster ============================================================

# Template
192.168.56.254  template.patroni.mydomain    template

# DCS
192.168.56.10   dcs-00.patroni.mydomain      dcs-00
192.168.56.11   dcs-01.patroni.mydomain      dcs-01
192.168.56.12   dcs-02.patroni.mydomain      dcs-02

# Proxy
192.168.56.20   proxy-00.patroni.mydomain    proxy-00
192.168.56.21   proxy-01.patroni.mydomain    proxy-01

# Database
192.168.56.70   db-00.patroni.mydomain       db-00
192.168.56.71   db-01.patroni.mydomain       db-01
192.168.56.72   db-02.patroni.mydomain       db-02
192.168.56.73   db-03.patroni.mydomain       db-03

# App
192.168.56.100  app-00.patroni.mydomain      app-00
EOF
```

#### Configuração de repositórios

####  ???

**[#]** Instalação do pacote para o repositório EPEL:
```bash
sudo dnf install -y 'dnf-command(config-manager)'
sudo dnf config-manager --enable pgdg-rhel9-extras
```

#### EPEL (Red Hat)

**[#]** Instalação do pacote para o repositório EPEL:
```bash
dnf install -y epel-release
```



##### PGDG (Debian)

**[#]** Instalar pacotes necessários para configurar o repositório PGDG:
```bash
apt install -y postgresql-common ca-certificates
```  

**[#]** Adicionar o repositório oficial PGDG ao sistema?:
```bash
/usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y
```  

#### PGDG (Red Hat)

**[#]** Instalação de pacotes necessários:
```bash
yum install -y redhat-lsb-core dnf
```  

**[#]** Desabilite o módulo PostgreSQL built-in:
```bash
dnf -qy module disable postgresql
```

**[#]** Criar uma variável de ambiente que captura a versão majoritária da
distro:
```bash
. /etc/os-release
DISTRO_VERSION="${VERSION_ID%%.*}"
```  
  
**[#]** Variável de ambiente para a URL de download do pacote de configuração
de repositório:
```bash
URL='https://download.postgresql.org/pub/repos/yum/reporpms/'
URL+="EL-${DISTRO_VERSION}-`uname -m`/pgdg-redhat-repo-latest.noarch.rpm"
```  
  
**[#]** Instalação do pacote de configuração do repositório PGDG:
```bash
dnf install -y ${URL}
```  



#### Network manager

Para uniformizar a configuração de rede será utilizado o Network Manager.

**[#]** Instalação do Network Manager:
```bash
# Debian
apt install -y network-manager

# Red Hat
dnf install -y NetworkManager
```

**[#]** Habilite o serviço do Network Manager:
```bash
systemctl enable --now NetworkManager
```

**[#]** Criar o script que muda hostname e IP da máquina:
```bash
vim /usr/local/bin/host-ip
```
```bash
#!/bin/bash

# Show usage help
usage() {
  cat << USAGE
Usage: `basename "$0"` <hostname> <ip/netmask> <interface>

Parameters:
  hostname    Host name (e.g. srv01.my.domain)
  ip/netmask  IPv4 address in CIDR notation (e.g. 192.168.56.70/24).
              If the netmask is omitted, /24 is used.
  interface   Network interface name (e.g. enp0s9)

Example:
  sudo `basename "$0"` srv01.my.domain 192.168.56.70/24 enp0s9
USAGE
}

# Check that all 3 parameters were provided
if [ $# -ne 3 ]; then
  usage
  exit 1
fi

# Hostname
HNAME="${1}"

# IP address (IP/netmask)
IP="${2}"

# Interface name
IF_NAME="${3}"

# Must run as root
if [ "${EUID}" -ne 0 ]; then
  echo "Error: run as root (use sudo)." >&2
  exit 1
fi

# Validate the IP format (append /24 if no netmask was given)
if ! [[ "${IP}" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}(/[0-9]{1,2})?$ ]]; then
  echo "Error: invalid IP: ${IP}" >&2
  usage
  exit 1
fi
[[ "${IP}" == */* ]] || IP="${IP}/24"

# Check that the interface exists
if ! nmcli device show "${IF_NAME}" > /dev/null 2>&1; then
  echo "Error: interface ${IF_NAME} not found." >&2
  exit 1
fi

# Get the connection name
CONN_NAME=`nmcli -g GENERAL.CONNECTION device show "${IF_NAME}"`

if [ -z "${CONN_NAME}" ]; then
  # No profile for this interface: create one with a static IP
  CONN_NAME="${IF_NAME}"
  nmcli connection add type ethernet ifname "${IF_NAME}" con-name "${CONN_NAME}" \
    ipv4.method manual \
    ipv4.addresses "${IP}" || exit 1
else
  # Existing profile: switch to a static IP with the new address
  nmcli connection modify "${CONN_NAME}" \
    ipv4.method manual \
    ipv4.addresses "${IP}" || exit 1
fi

# Bring the connection up again to apply the change
nmcli connection up "${CONN_NAME}" || exit 1

# Configure the hostname
hostnamectl set-hostname "${HNAME}"

# Show the result
echo "Hostname: `hostname -f`"
ip -4 addr show "${IF_NAME}"
```

**[#]** Permissão de execução para o script:
```bash
# Grant execution permission for the script
chmod +x /usr/local/bin/host-ip
```

Uso:

```
sudo host-ip                                   # shows the help
sudo host-ip srv01 192.168.56.70/24 enp0s9     # applies the configuration
```
