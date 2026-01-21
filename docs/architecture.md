###Arquitetura baseada em dois containers:

Usuário
 |
 '-- Debian 13 App
      |-- Python App
      |-- Zabbix Agent 2
      '-- SSH
          |
          V
       MariaDB (rede interna)