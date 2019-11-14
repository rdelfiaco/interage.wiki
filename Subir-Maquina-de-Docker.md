# Local
Pesquisar pelo texto `TROCA DADOS SERVIDOR`

Comentar e descomentar informações referentes:
1. Mudar  versão. (base-layout-component.tx)
2. Botão de Servidor de Teste (base-layout.html)
3. HTTP (shared/services/connectHTTP.ts)
4. Servidor do Bando (server/src/config/dbConnection.js)
5. Porta do servidor (server/src/config/nodeStart.js)

Depois gerar a versão com o comando `ng build --prod --aot true --output-path ../producao`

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


## Alterar remote

git remote remove origin
git remote add origin 'url do repositorio'
git remote show origin



systemctl restart docker.service