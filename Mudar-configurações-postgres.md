Conectar na maquina via SSH

Entrar no arquivo `vim /var/lib/pgsql/9.6/data/pg_hba.conf` e editar as configurações

## Após editar as configurações, não fazer stop e start no postgres.

executar os seguintes comando:

1. `su postgres`
2. `psql`
3. `select pg_reload_conf();`