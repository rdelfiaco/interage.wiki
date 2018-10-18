# Local
Pesquisar pelo texto `TROCA DADOS SERVIDOR`

Comentar e descomentar informações referentes:
1. a versão.
2. Servidor do Bando
3. HTTP
4. Botão de Servidor de Teste

Depois gerar a versão com o comando `ng build --prod --output-path ../producao`

Fazer Commit da versão

Gerar Tag para subir para o servidor. `git tag t.1.0.1`

subir a tag criada `git push --tags`


# Servidor Remoto

`docker ps -a` para listar as maquinas de docker do servidor;

Copiar o id do conteiner e executar o comando abaixo para entrar na maquin
`docker exec -it c019c3553504 bash`

Depois executar os comando:
1. `git pull --tags`
2. `git checkout tags/t.1.0.0`

## Na maquina do angular não é necessário fazer o restart da maquina docker, na versão do nodejs é necessário executar os próximos comando;

1. `exit`
2. `docker restart c019c3553504`