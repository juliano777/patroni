# Preparativos Red Hat

## ???

**[#]** Instalação do pacote para o repositório EPEL:
```bash
sudo dnf install -y 'dnf-command(config-manager)'
sudo dnf config-manager --enable pgdg-rhel9-extras
```

## EPEL (Red Hat)

**[#]** Instalação do pacote para o repositório EPEL:
```bash
dnf install -y epel-release
```

## PGDG (Red Hat)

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

--- 

[![Voltar](/img/back.png) **Voltar**](README.md)  
[![Home](/img/home.png) **Home**](https://github.com/juliano777/patroni)