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

> **Observação**  
>
> Nota-se no exemplo acima comandos diferentes, porém, para o mesmo
> propósito, em distribuições diferentes.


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

---

# Conteúdo

- [**Preparativos gerais**](00_prepare/README.md)
  - [**Preparativos Debian**](00_prepare/debian/README.md)
  - [**Preparativos Red Hat**](00_prepare/rh/README.md)
- [**DCS**](01_dcs/README.md)
  - [**etcd**](01_dcs/etcd/README.md)
  - [**Consul**](01_dcs/consul/README.md)
  - [**ZooKeeper**](01_dcs/zookeeper/README.md)
- [**DB**](02_db/README.md)
  - [**PostgreSQL**](02_db/postgresql.md)
  - [**EnterpriseDB Postgres Advanced Server (EPAS)**](02_db/epas.md)
- [**Patroni**](03_patroni/README.md)
- [**Proxy**](04_proxy/README.md)
  - [**HAProxy**](04_proxy/haproxy.md)