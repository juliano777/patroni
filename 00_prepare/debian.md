# Preparativos Debian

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